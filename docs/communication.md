# Communication Contract

## Conventions

**Type notation:** `string`, `int`, `float`, `bool`, `uuid`, `datetime` (ISO 8601, UTC), `enum(a|b)`,
`[T]` list, `map<K,V>`, `T?` nullable/optional.

| Service | Port | Path prefix |
|---|---|---|
| **Gateway** | 8080 | all of the below, plus `/sagas` (internal), `/ws/game`, `/logs`, `/health`, `/status`, `/metrics` |
| Message Broker | 8091 HTTP, 8092 gRPC | `/call/{service}/…`, `/topics`, `/dead-letters` (see [Message broker](#message-broker)) |
| Service Discovery | 8089 | `/services` (see [Scaling](#scaling)) |
| Player | 8081 | `/auth`, `/players`, `/trades` |
| Game | 8082 | `/game` |
| Exam | 8083 | `/exams` |
| World | 8084 | `/world` |
| Zombie | 8085 (gRPC 9085) | `/zombies` |
| Resource | 8086 (gRPC 9086) | `/resources` |
| Base | 8087 (gRPC 9087) | `/base` |
| Crafting | 8088 (gRPC 9088) | `/crafting` |

Every service also serves `GET /health`, `GET /status`, `GET /metrics` and `GET /internal/logs`
(see [Operations](#operations)).

**Caller:** `client` = the game client acting as a logged-in player; `internal` = another service.

**Errors** — every non-2xx response has the same body:

```json
{ "error": { "code": "INSUFFICIENT_RESOURCES", "message": "Need 10 wood, have 4" } }
```

`401 UNAUTHENTICATED`, `403 FORBIDDEN` and `400 VALIDATION_ERROR` apply everywhere and are not
repeated per endpoint.

**Idempotency** — endpoints marked **Idempotent: yes** require an `Idempotency-Key: <uuid>` header.
A repeated key returns the original response and performs no second write. Keys are kept for 24h.

---

## Gateway

Every client request enters through the API Gateway (`http://gateway:8080` inside compose,
http://localhost:8080 from the host). The gateway decides who is calling and hands the request to
the [message broker](#message-broker), which delivers it to an instance of the service owning the
path prefix above. It never picks an instance itself and has no load balancer or circuit breaker.

- **Authorization:** the gateway verifies the player JWT (`Authorization: Bearer <jwt>` or the
  `access_token` cookie) before forwarding; `401 UNAUTHENTICATED` if it is missing or invalid.
  `POST /auth/register`, `POST /auth/login` and `GET /auth/jwks` are public. The `Authorization`
  header is never forwarded; the service receives `X-Player-Id: <sub>` set by the gateway (a
  client-sent `X-Player-Id` is overwritten). Internal callers keep their own `X-Player-Id`.
- **Login cookie:** the `access_token` cookie carries the same JWT, so it is not forwarded either:
  the gateway removes it from the `Cookie` header (other cookies are kept). Access is decided only
  at the gateway; every service reads the acting player from `X-Player-Id` and never sees or
  verifies the token.
- **`X-Caller: client`:** the broker sets its own `X-Internal-Key` on every call it delivers, so the
  key alone no longer tells a service from a player. The gateway marks every request from outside
  with `X-Caller: client` (a client cannot set it; it is always replaced). A service must treat such
  a request as the player's: owner checks apply, internal-only routes answer `403`.
- **Transport:** `Broker.Call` over gRPC by default (`BROKER_TRANSPORT=grpc`), or
  `ANY /call/{service}/{path}` over HTTP.
- **Only client routes:** service-to-service endpoints (`/<prefix>/internal/...`) and the old
  event stream negotiation (`GET /ws/{producer}`) are not served (`404`). While a service still
  calls others through the gateway, `LEGACY_SERVICE_ROUTES=true` lets callers holding a valid
  `X-Internal-Key` reach them again; clients never.
- **Limits:** `504 GATEWAY_TIMEOUT` past the task timeout, `429 TOO_MANY_REQUESTS` (with
  `Retry-After`) over the concurrent task limit. The broker's own refusals pass through: `429`
  (queue full), `503 SERVICE_UNAVAILABLE` (no healthy instance, every breaker open, broker down),
  `504`. Every response names the instance that answered in `X-Upstream-Instance`. Services apply
  their own limits and answer `408 REQUEST_TIMEOUT` / `429 TOO_MANY_REQUESTS`.
- **WebSockets** are negotiated, not relayed: `GET /ws/game` returns
  `{ "url": "ws://localhost:8090/game", "protocol": "socket.io", "path": "/socket.io" }` for the
  client. The socket is then opened directly on Game.
- **`GET /logs`** collects the logs of every instance (see [Operations](#operations)).

## Message broker

The Camus Message Broker (`http://broker:8091` and `broker:8092` for gRPC, inside compose) carries
every request between the gateway and the services and between services, and every event.
`X-Internal-Key` is required on every route except `/health`, `/status` and `/metrics`.

### Requests (subscriber-based queues)

`ANY /call/{service}/{original path}` (e.g. `GET /call/world/world/rooms/12`), or `Broker.Call`
over gRPC. The caller names the service, never an instance. The broker:

1. queues the call in a bounded FIFO per target service (`429` with `Retry-After` when full);
2. picks a healthy instance with room, **least load** first:
   `(broker in-flight + Discovery active_tasks) / max_concurrent_tasks` (`LB_STRATEGY`);
3. guards every instance with a circuit breaker: 3 failures (timeout, connection error, `5xx`) within
   `TASK_TIMEOUT_MS` × 3.5 trip it, and the instance is reported to Discovery;
4. **reroutes** a failed call to another instance within the deadline when repeating it cannot write
   twice (the connection failed before sending, a `GET`/`HEAD`/`OPTIONS`, or an `Idempotency-Key`);
5. answers with the instance's status and body unchanged, plus `X-Upstream-Instance` and
   `X-Reroutes`; its own refusals are `429`, `503` and `504`.

Forwarded to the instance: `X-Player-Id`, `X-Caller`, `Idempotency-Key`, `Content-Type`, `Accept`.
The broker sets its own `X-Internal-Key`, `X-Request-Id` and `X-Timeout-Ms` (the caller's remaining
budget, capped at 10 s; over gRPC the deadline). `Authorization` and `Cookie` are dropped.

An instance that registered a `grpc_url` is called over gRPC (`broker.v1.Endpoint/Handle`), the
others over HTTP. The contract is `proto/broker/v1/broker.proto` in the broker repository:

```proto
service Broker   { rpc Call(CallRequest) returns (CallResponse);  rpc Publish(Event) returns (PublishAck); }
service Endpoint { rpc Handle(CallRequest) returns (CallResponse); rpc Deliver(Event) returns (DeliveryAck); }
```

`Handle` runs the request through the service's own router; `Deliver` runs `POST /internal/events`.
Metadata `x-internal-key` and `x-request-id` replace the headers. gRPC refusals map back as
`RESOURCE_EXHAUSTED` 429, `UNAVAILABLE` 503, `DEADLINE_EXCEEDED` 504.

### Events (topic-based queues)

A producer publishes without knowing who consumes: `POST /topics/{topic}/events` (or
`Broker.Publish`), where the topic is the event name `<service>.<event>`. A service subscribes by
listing the topics in its [Discovery registration](#service-discovery) (`"topics": [...]`). The
broker keeps one **durable queue** per (topic, subscriber service) and delivers each event to one
healthy instance of every subscriber as `POST /internal/events` (or `Endpoint.Deliver`).

| Topic | Producer | Subscribers |
|---|---|---|
| `player.registered` | Player | Base, Resource |
| `player.leveled_up` | Player | Crafting |
| `game.action_completed` | Game | Resource |
| `game.presence_changed` | Game | Player |
| `resource.gathered` | Resource | Game |
| `exam.completed` | Exam | World, Game, Crafting |
| `world.wing_unlocked` | World | Game, Crafting |

- **Publish:** `202` once the event is in every subscriber's queue and on disk (`STORAGE=log`,
  fsynced). A repeated `eventId` within 24 h answers `202` and enqueues nothing. `400` for an
  invalid envelope or a `type` other than the topic. Producers keep their outbox and mark a row
  sent only after the `202`.
- **Deliver:** `2xx` acks. `5xx` or a timeout retries after 1 s, 2 s, 4 s … 30 s on another
  instance; a `4xx` other than `408`/`429`, or more than 5 attempts, moves the event to the **dead
  letter channel** (`GET /dead-letters`). Delivery is at least once: consumers deduplicate on
  `eventId` and answer `2xx` only after persisting.
- **Durability:** queues, pending deliveries, dead letters and subscriptions survive a broker
  restart. While a subscriber has no usable instance (stopped, redeployed, every breaker open) its
  events wait in its queue without using up attempts, and its subscriptions stay until one of its
  instances registers without the topic.
- **Ordering:** one event in flight per queue, so a subscriber sees a producer's events in order;
  a failing event blocks only its own queue.
- **Operations:** `GET /topics` (subscribers, queue depth, in flight, totals),
  `GET /dead-letters?topic=&subscriber=&reason=&limit=&after=`.

### Envelope

Every event carries the same envelope. `type` is the event name, `<service>.<event>`:

```json
{
  "eventId": "6f1c0c3e-…",
  "type": "exam.completed",
  "version": 1,
  "occurredAt": "2026-09-09T18:04:11Z",
  "payload": { }
}
```

### Lab 3 event streams (until every producer publishes to the broker)

Before the broker every producer served its events on a `GET /events` WebSocket (`subscribe` /
`event` / `ack` frames with a per-producer `seq`), negotiated at the gateway with
`GET /ws/{producer}`. Services that have not moved yet still use it, with the gateway's
`LEGACY_SERVICE_ROUTES=true`. New code publishes to and consumes from broker topics.

## Sagas

A change that spans several services' databases is a **saga** coordinated by the gateway: local
transactions, one per service, each with a compensation that undoes it. No two-phase commit: a
participant is never left holding locks until a coordinator decides. The coordinator stores every state change in
`gateway-db` before the next step and calls the steps through the broker.

| Saga | Steps (✗ = compensation, **pivot** = nothing is undone after it) | For |
|---|---|---|
| `spend-for-item` | Resource reserve, 900 s (✗ release) → **Player add item** → Resource commit | Crafting's craft, Base's Kiki reward |
| `tourist-attack` | Zombie read → Resource steal (✗ refund) → **Player take XP** | Game's tourist zombie hit |

**What a participant owes the coordinator:** every step and compensation is idempotent under its
`Idempotency-Key` (or naturally), answers `4xx` only when it changed nothing, and a compensation with nothing to undo succeeds.

> Player's `POST /players/{id}/inventory` (what it serves instead of the contract's
> `.../inventory/items`) does not honour the key yet. The coordinator therefore never repeats it: a saga
> that cannot tell whether it was applied becomes `stuck`.

All routes need `X-Internal-Key`; anyone else gets `404`. Services reach them through the broker as
`/call/gateway/sagas/...`.

<details>
<summary><b>POST</b> <code>/sagas/{name}</code> — Start a saga</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (the key is the saga's id)

Waits up to `?wait=` seconds (default 5, 0-20) for the saga's end.

```json
// spend-for-item
{ "playerId": 42, "resources": { "wood": 4 }, "itemId": "barricade_kit", "quantity": 1 }
// tourist-attack; steps the zombie's abilities do not allow are skipped
{ "playerId": 42, "zombieId": 9, "encounterId": "a5c2…", "xp": 25, "resources": { "food": 3 } }
```

| Code | When |
|---|---|
| `200` | Completed; body is the `Saga` |
| `202` | Still `running` or `compensating`, or `stuck`; `Location: /sagas/{id}` |
| `400 VALIDATION_ERROR` | Invalid body, or the `Idempotency-Key` is not a UUID |
| `404 SAGA_NOT_FOUND` | No saga is called that |
| `409` | Compensated: `{ "error": { the failed step's code and message }, "saga": Saga }` |
| `409 IDEMPOTENCY_KEY_REUSED` | The key started another saga |
| `503 SERVICE_UNAVAILABLE` | `gateway-db` does not answer |

</details>

<details>
<summary><b>GET</b> <code>/sagas</code>, <code>/sagas/{id}</code> — Look at sagas</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

The list takes `?status=`, `?name=` and `?limit=` (50, max 200); one saga also has its `log`.
`404 SAGA_NOT_FOUND`.

</details>

<details>
<summary><b>POST</b> <code>/sagas/{id}/retry</code> — Continue a stuck saga</summary>

**Caller:** internal (operator) · **Auth:** `X-Internal-Key` · **Idempotent:** no

Calls the step it is stuck on again; with `?done=true`, after checking that the step was applied, skips it.

| Code | When |
|---|---|
| `202` | It goes on; body is the `Saga` |
| `404 SAGA_NOT_FOUND` | No such saga |
| `409 SAGA_NOT_STUCK` | It is not stuck |

</details>

<details>
<summary>Saga</summary>

```
Saga { sagaId: uuid, name: string, status: enum(running|compensating|completed|compensated|stuck),
       step: string?, attempts: int, input: object, results: map<string, object>,
       error: { step: string, code: string, message: string }?, createdAt: datetime, updatedAt: datetime,
       log: [{ at: datetime, step: string, phase: string, outcome: string, by: string,
               attempt: int?, code: string?, message: string? }]? }
```

</details>

## Caching

Three Valkey shards (`redis-0..2`) hold short-lived copies, placed by consistent hashing in the
clients ([how and why](consistent-hashing.md)). A shard that fails is skipped, and with none up everything
works from the databases.

| Data | Owner | Kept for | Invalidated by |
|---|---|---|---|
| Verified token claims | Gateway | 300 s, at most the token's `exp` | `POST /auth/logout` (revocation on two shards) |
| `GET /zombies`, `GET /zombies/{id}` | Zombie | 300 s | Any definition written |
| `GET /resources/players/{id}`, its `/ledger` (newest page) | Resource | 30 s, at most the next reservation's expiry | The commit of any write to the player's rows |
| `GET /exams/questions` (per `subject`), `GET /exams/questions/{id}` | Exam | 300 s | Any question created, replaced or deleted |
| `GET /exams/players/{id}`, its `/achievements` | Exam | 60 s | One of the player's exams graded |
| `GET /world/rooms` (per query), `/world/rooms/{id}`, `/world/wings`, `/world/wings/{id}`, `/world/spawn-points` (per query), `/world/spawn-points/{id}` | World | 300 s | Any map change committed: an admin write, or a wing unlocked by `exam.completed` |

Cached answers carry `X-Cache: hit | miss | off` and `X-Cache-Shard`. Keys start with the service's name. Decisions
(reserve, commit, steal, drawing an exam's questions) never read the cache. A `404` is never cached.

Exam and World also read their plain GETs from a replica of their database (the cluster's HAProxy
port 5433) and write on the primary (5432). An item a replica does not have yet is read from the
primary, so a read right after a create never answers `404`. While the cluster elects a new primary,
their requests are retried, then answered `503 DATABASE_UNAVAILABLE` with `Retry-After`. Their
`GET /status` adds `checks.db_replica` (`up`, `primary` when HAProxy serves 5433 from the primary,
`down`, `off`); only a primary that is down makes it `503`.

## Authentication

### Player session

`POST /auth/login` sets a cookie. The client never handles the token directly.

```
Set-Cookie: access_token=<jwt>; HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=86400
```

The cookie is a JWT signed by Player Service with RS256:

```json
{ "sub": 42, "username": "razvan", "iat": 1757440000, "exp": 1757526400 }
```

The gateway verifies the signature with Player Service's public key from `GET /auth/jwks` (fetched
through the broker, cached, refreshed hourly, `kid` selects the key) and rejects a missing or
invalid token with `401 UNAUTHENTICATED`. Neither the cookie nor the `Authorization` header is
forwarded: the service receives the verified `sub` as `X-Player-Id`, with `X-Caller: client`, and
trusts it. Endpoints taking a `{id}` for a player return `403 FORBIDDEN` if it differs from
`X-Player-Id`, unless the caller is internal (a request with `X-Caller: client` never is). Wherever
an endpoint below says **Auth: cookie**, read it as "a logged-in player, identified by
`X-Player-Id`".

### Service-to-service

Internal endpoints require `X-Internal-Key: <shared secret>` (from environment, never committed)
and no `X-Caller: client`. Services call each other only through the broker, which sends its own
key. A service acting for a player also sends `X-Player-Id: <int>` so the callee can attribute the
write.

---

## Data ownership

Each service owns its own database instance. No shared tables, no cross-service joins, no reading
another service's DB. Data owned elsewhere is fetched through the broker or received as broker
events.

| Service | Store |
|---|---|
| Player, Exam, World, Zombie, Base, Crafting, Resource | PostgreSQL, one database per service |
| Game | Redis (live session and timer state), PostgreSQL (session history) |
| Gateway | PostgreSQL (its sagas) |
| Broker | `events.log` on the `broker-data` volume (queues, dead letters, subscriptions) |

---

## Scaling

Every service runs as one or more instances that register with Service Discovery; the broker
balances requests and events across them. These rules apply to every service, whatever its language.

### Instances

- Every running instance has a `service` name (lowercase, as in the port table: `player`,
  `base`, …) and a unique `instance_id`, by default `<service>-<hostname>` (under Docker the
  hostname is the container id, e.g. `base-3f2a9c41d0e2`). Set by `SERVICE_NAME` / `INSTANCE_ID`.
- **Instance-agnostic.** All state lives in the service's database; nothing another replica needs
  is kept in memory. Game keeps live sessions in Redis.
  - The broker delivers each event to one instance; marking it processed happens in the same
    transaction as its effect.
  - An `Idempotency-Key` is claimed in the database before the request runs. A duplicate that
    arrives while the first is still running (on any instance) gets
    `409 IDEMPOTENCY_KEY_IN_USE` with `Retry-After: 1`.
- **Limits are per instance:** the task timeout and the concurrent task limit apply to each
  replica on its own.

### Service Discovery

`http://discovery:8089` inside compose (`DISCOVERY_URL`), http://localhost:8089 from the host.
Every route except `/health`, `/status` and `/metrics` needs `X-Internal-Key`.

| Method | Path | Body / answer |
|---|---|---|
| `POST` | `/services/register` | `{ "service", "instance_id", "url", "grpc_url"?, "topics"? }` → `201` new, `200` refreshed |
| `PUT` | `/services/{service}/instances/{id}/heartbeat` | `204`; `404` = not registered, register again |
| `DELETE` | `/services/{service}/instances/{id}` | `204` |
| `GET` | `/services` | every service with its instances (`healthy`, `load`, `grpc_url`, `topics`, …) |
| `GET` | `/services/{service}/instances?healthy=true` | the healthy instances |
| `POST` | `/services/{service}/instances/{id}/failures` | `{ "reporter", "reason" }` → `202`: a circuit breaker tripped |
| `GET` | `/health`, `/status`, `/metrics` | public |
| `GET` | `/internal/logs` | recent log lines (see [Operations](#operations)) |

- `grpc_url` (`host:port`): where the broker calls the instance over gRPC; without it, over HTTP.
- `topics` (`["player.registered"]`): the events the broker delivers to the service.

**What every instance does:**
1. **On startup:** register with its own address, `http://<container IP>:<port>` (not the compose
   service name, which resolves to every replica), its `grpc_url` and its `topics`. Retry with a
   backoff of 1 s doubling to 30 s until Discovery answers.
2. **While running:** send a heartbeat about every 10 s (Discovery drops an instance after 30 s
   without any sign of life). A `404` means Discovery restarted or expired it: register again.
3. **On `SIGTERM`:** deregister first, then stop accepting requests and finish the ones in flight.

**Health checks and alerts:** Discovery calls every instance's `GET /status` every 5 s (in
compose).
- A timeout, an error or a non-`200` answer is a failed check. 3 in a row take the instance out
  of rotation; a passed check brings it back.
- Load = `active_tasks / max_concurrent_tasks`. At 0.7 Discovery logs a warning. At 0.9 it raises
  a critical alert.
- Critical load, an instance that stops answering, expires or is removed by a breaker, and its
  recovery are logged and also sent to Telegram (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHATS_IDS`), at
  most once per 5 minutes per alert and instance.

### `GET /status`

Public, outside the task limits, answered by every service in the same shape:

```json
{
  "service": "base", "instance": "base-3f2a9c41d0e2", "status": "ok", "uptime_s": 1234,
  "load": { "active_tasks": 3, "max_concurrent_tasks": 100 }
}
```

`200` when the instance can serve requests; anything else (for example `503` with
`"status": "unavailable"` when its database is down) counts as a failed health check.

### Routing, load balancing and circuit breakers

All in the broker (see [Requests](#requests-subscriber-based-queues)): the broker polls
`GET /services` every 2 s, sends each call to a healthy instance with room (least load), trips a
per-instance breaker after 3 failures in `TASK_TIMEOUT_MS` × 3.5, reports the instance to
Discovery, and reroutes the call to another instance when that is safe. A request that finishes or
undoes a spend (Resource commit and release) is let through even while every breaker is open.
Services and the gateway keep no breaker or balancer of their own.

---

## Operations

### Logs

Every service logs the same way: one JSON object per line on stdout, at `LOG_LEVEL`
(`debug`, `info`, `warn`, `error`; default `info`).

| Key | Content |
|---|---|
| `time` | UTC with milliseconds: `2026-10-27T15:04:05.123Z` |
| `level` | `DEBUG`, `INFO`, `WARN` or `ERROR` |
| `service` / `instance` | the instance's `service` name and `instance_id` |
| `msg` | short fixed text with no values in it (`"request finished"`, not `"request 17 finished"`) |
| `request_id` | on every line logged while handling a request or an event |

- **Request id:** take `X-Request-Id` from the incoming request or mint one, return it in the
  response and send it on every call to another service.
- **Message names:**
  - `request finished`, once per request: `method`, `path`, `status`, `duration_ms`, `caller`,
    `player_id`. `INFO`, `WARN` for 4xx, `ERROR` for 5xx, `DEBUG` for `/health`, `/status`,
    `/metrics` and `/internal/logs`.
  - `upstream call finished` / `upstream call failed`: `target`, `target_instance`, `status`,
    `duration_ms`, `error`.
  - `event consumed`: `producer`, `event_type`, `event_id`, `outcome`.
  - `event published`, `concurrency limit reached`, `task timeout exceeded`, `auth rejected`
    (`reason`), `circuit breaker tripped`.
  - Startup and shutdown: `service starting` (non-secret configuration), `service ready`,
    `service stopped`.
  - Discovery: `registered with discovery`, `discovery registration failed`.
  - Business actions: `base created`, `item crafted`, `exam graded`, … with the ids involved.
- **Rules:**
  - Keys are `snake_case`; durations end in `_ms` / `_s`.
  - Ids are strings (`"player_id":"17"`); statuses, durations, counts and load are numbers.
  - `path` has no query string.
  - Never log tokens, cookies, `X-Internal-Key`, passwords, secrets or request / response bodies.

```json
{"time":"2026-10-27T15:04:05.123Z","level":"INFO","service":"base","instance":"base-3f2a9c41d0e2","msg":"request finished","request_id":"9b1e0c3a4f5d4e6b","method":"POST","path":"/base/players/17/upgrades","status":201,"duration_ms":42,"caller":"player","player_id":"17"}
{"time":"2026-10-27T15:04:09.000Z","level":"ERROR","service":"broker","instance":"broker-a1b2c3d4e5f6","msg":"circuit breaker tripped","target":"crafting","target_instance":"crafting-77de01aa9b3c","failures":3}
```

### Log collection: `GET /internal/logs` and `GET /logs`

Every instance keeps its last `LOG_BUFFER_LINES` (5000) lines in memory, exactly as written to
stdout, and serves them:

`GET /internal/logs?since=&until=&level=&request_id=&limit=` — `X-Internal-Key` required, `403`
with `X-Caller: client`, outside the task limits.

| Query | Meaning |
|---|---|
| `since`, `until` | RFC 3339, inclusive |
| `level` | minimum level: `debug` (default), `info`, `warn`, `error` |
| `request_id` | only the lines of that request |
| `limit` | default 1000, max 5000; the newest matching lines are kept |

`200`, `Content-Type: application/x-ndjson`, one line per log line, oldest first; `X-Log-Oldest`
(time of the oldest line kept) and `X-Log-Buffered` (lines kept). `400 VALIDATION_ERROR` for a bad
query.

The gateway's `GET /logs` (`X-Internal-Key`) asks every instance Discovery lists, Discovery itself
and its own buffer, merges the lines by time and returns the newest `limit` (max 10000) as an NDJSON
attachment. `since` / `until` also take durations (`15m`, `2h`; default the last 15 minutes) and
`service` / `instance` filter the sources. `X-Logs-Sources` names the instances that answered,
`X-Logs-Missing` the others with the reason (`404`, `not_ndjson`, `timeout`).

### Metrics

`GET /metrics` (public, Prometheus text format) on the gateway, Discovery, the broker and every
service. Prometheus (`:9090`) scrapes them every 5 s and Grafana (`:3001`) shows the
"Kahoot With Undead" dashboard. Shared names: `http_requests_total{method,route,status}`,
`http_request_duration_seconds{method,route}`, `upstream_calls_total{target,status}`,
`events_consumed_total{type,outcome}`, `active_tasks`, `max_concurrent_tasks`.

---

## Player Service

Identity, session, profile, friends, XP/levels, inventory, trading.

### Endpoints

<details>
<summary><b>POST</b> <code>/auth/register</code> — Create a player account</summary>

**Caller:** client · **Auth:** none · **Idempotent:** no

Creates the account with level 1 and 0 XP and an empty inventory, then publishes
`player.registered` so Base and Resource can create their per-player rows. Does not log the
player in — call `/auth/login` afterwards. Passwords are stored as bcrypt hashes.

**Request body**

```json
{ "username": "razvan", "password": "hunter2hunter2" }
```

| Field | Type | Rules |
|---|---|---|
| `username` | string | 3–20 chars, `[a-z0-9_]`, unique (case-insensitive) |
| `password` | string | 8–72 chars |

**Responses**

| Code | When |
|---|---|
| `201` | Account created |
| `409 USERNAME_TAKEN` | Username already exists |

```json
// 201
{ "id": 42, "username": "razvan", "createdAt": "2026-09-09T18:04:11Z" }
```

</details>

<details>
<summary><b>POST</b> <code>/auth/login</code> — Log in and receive the session cookie</summary>

**Caller:** client · **Auth:** none · **Idempotent:** no

Verifies credentials and sets the `access_token` cookie described in [Authentication](#authentication).
The response body carries only what the client needs to render the current player; the token
itself is never in the body.

**Request body**

```json
{ "username": "razvan", "password": "hunter2hunter2" }
```

**Responses**

| Code | When |
|---|---|
| `200` | Cookie set |
| `401 INVALID_CREDENTIALS` | Unknown username or wrong password (same error for both) |

```json
// 200   + Set-Cookie: access_token=…; HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=86400
{ "id": 42, "username": "razvan" }
```

</details>

<details>
<summary><b>POST</b> <code>/auth/logout</code> — Clear the session cookie</summary>

**Caller:** client · **Auth:** cookie · **Idempotent:** yes (naturally)

Clears the cookie (`Max-Age=0`). Tokens are stateless, so an already-issued JWT stays valid until
`exp`; logout only removes it from the browser.

**Responses**

| Code | When |
|---|---|
| `204` | Cookie cleared |

</details>

<details>
<summary><b>GET</b> <code>/auth/jwks</code> — Public keys for JWT verification</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

Returns the current signing keys in JWK format. Services cache this for one hour and re-fetch on
an unknown `kid`. Key rotation publishes the new key here at least an hour before it is used.

**Responses**

```json
// 200
{ "keys": [ { "kty": "RSA", "kid": "2026-09", "use": "sig", "alg": "RS256", "n": "…", "e": "AQAB" } ] }
```

</details>

<details>
<summary><b>GET</b> <code>/players/me</code> — Current player's profile</summary>

**Caller:** client · **Auth:** cookie · **Idempotent:** —

Shorthand for `GET /players/{sub}`.

**Responses**

```json
// 200
{ "id": 42, "username": "razvan", "level": 7, "xp": 1420, "online": true }
```

</details>

<details>
<summary><b>GET</b> <code>/players/{id}</code> — A player's public profile</summary>

**Caller:** client, internal · **Auth:** cookie or `X-Internal-Key` · **Idempotent:** —

Any logged-in player can read any other player's profile (needed for friends lists, lobbies and
trading). `online` is maintained from `game.presence_changed`.

| Path param | Type |
|---|---|
| `id` | int |

**Responses**

| Code | When |
|---|---|
| `200` | Found |
| `404 PLAYER_NOT_FOUND` | No such player |

```json
// 200
{ "id": 42, "username": "razvan", "level": 7, "xp": 1420, "online": true }
```

</details>

<details>
<summary><b>GET</b> <code>/players/{id}/friends</code> — Friends list</summary>

**Caller:** client · **Auth:** cookie, `{id}` must equal `sub` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `200` | List (may be empty) |
| `404 PLAYER_NOT_FOUND` | No such player |

```json
// 200
[ { "id": 17, "username": "ana", "online": false }, { "id": 23, "username": "vlad", "online": true } ]
```

</details>

<details>
<summary><b>POST</b> <code>/players/{id}/friends</code> — Add a friend</summary>

**Caller:** client · **Auth:** cookie, `{id}` must equal `sub` · **Idempotent:** no (409 on repeat)

Friendship is symmetric: one call creates both directions. There is no request/accept step.

**Request body**

```json
{ "friendId": 17 }
```

**Responses**

| Code | When |
|---|---|
| `201` | Friendship created |
| `404 PLAYER_NOT_FOUND` | `friendId` does not exist |
| `409 ALREADY_FRIENDS` | Already friends |
| `422 SELF_FRIEND` | `friendId == id` |

```json
// 201
{ "id": 17, "username": "ana", "online": false }
```

</details>

<details>
<summary><b>DELETE</b> <code>/players/{id}/friends/{friendId}</code> — Remove a friend</summary>

**Caller:** client · **Auth:** cookie, `{id}` must equal `sub` · **Idempotent:** yes (naturally)

Removes both directions.

**Responses**

| Code | When |
|---|---|
| `204` | Removed |
| `404 NOT_FRIENDS` | No such friendship |

</details>

<details>
<summary><b>POST</b> <code>/players/{id}/xp</code> — Grant or take XP</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes

Applies `delta` to the player's XP (negative for a tourist-zombie steal), floors at 0, recomputes
the level and publishes `player.leveled_up` if the level went up. Level thresholds are Player
Service's own concern; callers only read the returned `level`. Called by Game (action rewards,
exam rewards, zombie steals).

**Request body**

```json
{ "delta": 50, "reason": "exam" }
```

| Field | Type | Rules |
|---|---|---|
| `delta` | int | ≠ 0 |
| `reason` | enum(`action`\|`exam`\|`zombie_steal`) | |

**Responses**

| Code | When |
|---|---|
| `200` | Applied |
| `404 PLAYER_NOT_FOUND` | No such player |

```json
// 200
{ "xp": 1470, "level": 7 }
```

</details>

<details>
<summary><b>GET</b> <code>/players/{id}/inventory</code> — Inventory contents</summary>

**Caller:** client, internal · **Auth:** cookie (`{id}` = `sub`) or `X-Internal-Key` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `200` | List (may be empty) |
| `404 PLAYER_NOT_FOUND` | No such player |

```json
// 200
[
  { "itemId": "coffee", "name": "Coffee", "type": "consumable", "quantity": 3 },
  { "itemId": "improvised_weapon", "name": "Improvised Weapon", "type": "equipment", "quantity": 1 }
]
```

</details>

<details>
<summary><b>POST</b> <code>/players/{id}/inventory/items</code> — Add items to inventory</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes

Upserts: adds `quantity` to the existing stack or creates it. Called by Crafting (crafted output)
and Base (Kiki rewards). Item metadata (`name`, `type`) comes from Player Service's item catalogue;
an unknown `itemId` is rejected.

**Request body**

```json
{ "itemId": "improvised_weapon", "quantity": 1 }
```

| Field | Type | Rules |
|---|---|---|
| `itemId` | string | Must exist in the item catalogue |
| `quantity` | int | ≥ 1 |

**Responses**

| Code | When |
|---|---|
| `200` | Stack updated |
| `404 PLAYER_NOT_FOUND` | No such player |
| `422 UNKNOWN_ITEM` | `itemId` not in catalogue |

```json
// 200
{ "itemId": "improvised_weapon", "name": "Improvised Weapon", "type": "equipment", "quantity": 2 }
```

</details>

<details>
<summary><b>POST</b> <code>/trades</code> — Transfer items to another player</summary>

**Caller:** client · **Auth:** cookie · **Idempotent:** yes

The sender is `sub` — never taken from the body. In a single DB transaction: lock both inventories,
verify the sender holds at least `quantity`, subtract, add to the receiver, write the trade record.
Players in different lobbies or sessions can trade; only the receiver's existence matters.

**Request body**

```json
{ "toPlayerId": 17, "itemId": "coffee", "quantity": 2 }
```

**Responses**

| Code | When |
|---|---|
| `201` | Trade completed |
| `404 PLAYER_NOT_FOUND` | Receiver does not exist |
| `409 INSUFFICIENT_QUANTITY` | Sender holds fewer than `quantity` |
| `422 SELF_TRADE` | Receiver is the sender |

```json
// 201
{ "tradeId": "9b2e…", "status": "completed" }
```

</details>

### Events

<details>
<summary><b>publishes</b> <code>player.registered</code> — A new account was created</summary>

Emitted once per successful `/auth/register`. Base creates the player's starting base (FAF Cab,
level 1); Resource creates zero balances.

```json
{ "playerId": 42, "username": "razvan" }
```

**Consumers:** Base, Resource

</details>

<details>
<summary><b>publishes</b> <code>player.leveled_up</code> — A player reached a new level</summary>

Emitted from `POST /players/{id}/xp` when the recomputed level is higher than before. One event
per level gained.

```json
{ "playerId": 42, "level": 8 }
```

**Consumers:** Crafting (recipe availability)

</details>

<details>
<summary><b>consumes</b> <code>game.presence_changed</code> — Sets the <code>online</code> flag</summary>

Game emits this when a player's client connects to or disconnects from the `/game` socket. Player
stores the latest value; out-of-order delivery is resolved by `occurredAt`.

</details>

### Schemas

<details>
<summary>Player, InventoryItem</summary>

```
Player        { id: int, username: string, level: int, xp: int, online: bool }
InventoryItem { itemId: string, name: string, type: enum(consumable|cosmetic|equipment), quantity: int }
```

</details>

---

## Game Service

Lobbies, sessions, the day/night cycle, timed actions, zombie encounters. Owns no persistent player
or world data — coordinates the others and pushes live state over WebSockets.

### Endpoints

<details>
<summary><b>POST</b> <code>/game/lobbies</code> — Create a lobby</summary>

**Caller:** client · **Auth:** cookie · **Idempotent:** no

Creates a lobby with the caller as host and first member. Max 4 players.

**Responses**

```json
// 201
{ "lobbyId": "c1d4…", "hostId": 42, "players": [42], "status": "waiting" }
```

</details>

<details>
<summary><b>POST</b> <code>/game/lobbies/{id}/players</code> — Join a lobby</summary>

**Caller:** client · **Auth:** cookie · **Idempotent:** yes (naturally — joining twice is a no-op)

**Responses**

| Code | When |
|---|---|
| `200` | Joined (or already a member) |
| `404 LOBBY_NOT_FOUND` | No such lobby |
| `409 LOBBY_FULL` | Already 4 players |
| `409 LOBBY_STARTED` | Session already running |

```json
// 200
{ "lobbyId": "c1d4…", "hostId": 42, "players": [42, 17], "status": "waiting" }
```

</details>

<details>
<summary><b>DELETE</b> <code>/game/lobbies/{id}/players/me</code> — Leave a lobby</summary>

**Caller:** client · **Auth:** cookie · **Idempotent:** yes (naturally)

If the host leaves, the earliest remaining member becomes host. An empty lobby is deleted.

**Responses**

| Code | When |
|---|---|
| `204` | Left |
| `404 LOBBY_NOT_FOUND` | No such lobby |

</details>

<details>
<summary><b>POST</b> <code>/game/lobbies/{id}/start</code> — Start a session</summary>

**Caller:** client · **Auth:** cookie, must be the host · **Idempotent:** no

Creates a session from the lobby. On start Game loads the map (`GET /world/rooms`,
`GET /world/spawn-points`) and zombie definitions (`GET /zombies`) into Redis, places every player
in FAF Cab, and begins the first **day** phase. Phases alternate on a fixed timer (day 10 min,
night 5 min); every switch emits `cycle:changed`.

**Responses**

| Code | When |
|---|---|
| `201` | Session created |
| `403 NOT_HOST` | Caller is not the host |
| `404 LOBBY_NOT_FOUND` | No such lobby |
| `409 LOBBY_STARTED` | Already started |

```json
// 201
{
  "sessionId": "7a90…", "phase": "day", "cycle": 1, "phaseEndsAt": "2026-09-09T18:14:11Z",
  "players": [
    { "playerId": 42, "roomId": 1, "status": "idle" },
    { "playerId": 17, "roomId": 1, "status": "idle" }
  ]
}
```

</details>

<details>
<summary><b>GET</b> <code>/game/sessions/{id}</code> — Session snapshot</summary>

**Caller:** client · **Auth:** cookie, must be a session member · **Idempotent:** —

The full current state — used on reconnect before subscribing to the WebSocket stream.

**Responses**

| Code | When |
|---|---|
| `200` | Found |
| `404 SESSION_NOT_FOUND` | No such session or not a member |

```json
// 200
{
  "sessionId": "7a90…", "phase": "night", "cycle": 3, "phaseEndsAt": "2026-09-09T18:44:11Z",
  "players": [
    { "playerId": 42, "roomId": 3, "status": "busy" },
    { "playerId": 17, "roomId": 1, "status": "in_exam" }
  ]
}
```

</details>

<details>
<summary><b>POST</b> <code>/game/sessions/{id}/actions</code> — Start a timed action</summary>

**Caller:** client · **Auth:** cookie, must be a session member · **Idempotent:** no

Starts a timed action for the calling player. The player must be `idle` and the target room must
be unlocked (`GET /world/rooms/{roomId}`). Progress streams over `action:progress`; completion
is announced by `action:completed`.

| Type | Duration | On completion |
|---|---|---|
| `chop_benches` | 600 s | Publishes `game.action_completed`; Resource awards wood |
| `scavenge` | 300 s | Publishes `game.action_completed`; Resource awards the room's node resource |
| `clear_room` | 180 s | Room is zombie-free for the rest of the cycle |
| `barricade_room` | 120 s | Game calls Base `POST /base/players/{id}/barricades` — if Base returns `409`, the action ends as `interrupted` |
| `repair_base` | 240 s | Game calls Base `POST /base/players/{id}/upgrades { facility: "homeroom" }` — same failure rule |

**Request body**

```json
{ "type": "scavenge", "roomId": 3 }
```

**Responses**

| Code | When |
|---|---|
| `202` | Action started |
| `404 SESSION_NOT_FOUND` | No such session or not a member |
| `409 PLAYER_BUSY` | Player already has an action or is in an exam |
| `422 ROOM_LOCKED` | Room's wing is not unlocked |
| `422 INVALID_ACTION_FOR_ROOM` | e.g. `scavenge` in a room with no resource node |

```json
// 202
{
  "actionId": "e3f1…", "playerId": 42, "type": "scavenge", "roomId": 3,
  "status": "in_progress", "durationSeconds": 300, "completesAt": "2026-09-09T18:09:11Z"
}
```

</details>

<details>
<summary><b>GET</b> <code>/game/sessions/{id}/actions/{actionId}</code> — Action status</summary>

**Caller:** client · **Auth:** cookie, must be a session member · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `200` | Found |
| `404 ACTION_NOT_FOUND` | No such action in this session |

```json
// 200
{
  "actionId": "e3f1…", "playerId": 42, "type": "scavenge", "roomId": 3,
  "status": "completed", "durationSeconds": 300, "completesAt": "2026-09-09T18:09:11Z"
}
```

</details>

### WebSocket — namespace `/game`

Authenticated by the session cookie on handshake. A client joins one session at a time.

<details>
<summary><b>client → server</b> <code>session:join</code></summary>

Subscribes the socket to a session's events. Game emits `game.presence_changed { online: true }`
on the first join for that player and `{ online: false }` when the last socket disconnects.

```json
{ "sessionId": "7a90…" }
```

</details>

<details>
<summary><b>client → server</b> <code>session:leave</code></summary>

Unsubscribes. No payload.

</details>

<details>
<summary><b>server → client</b> <code>action:progress</code></summary>

Sent every 5 s while an action is running, to the acting player only.

```json
{ "actionId": "e3f1…", "progress": 0.42 }
```

</details>

<details>
<summary><b>server → client</b> <code>action:completed</code></summary>

Sent to the acting player. For gathering actions it is sent only after `resource.gathered`
arrives, so `gathered` reflects what Resource actually credited. `interrupted` actions carry
`reason`.

```json
{ "actionId": "e3f1…", "type": "scavenge", "status": "completed", "gathered": { "resourceType": "food", "amount": 12 } }
```

```json
{ "actionId": "b77c…", "type": "barricade_room", "status": "interrupted", "reason": "INSUFFICIENT_RESOURCES" }
```

</details>

<details>
<summary><b>server → client</b> <code>cycle:changed</code></summary>

Broadcast to the whole session on every phase switch.

```json
{ "sessionId": "7a90…", "phase": "night", "cycle": 3, "phaseEndsAt": "2026-09-09T18:44:11Z" }
```

</details>

<details>
<summary><b>server → client</b> <code>zombie:encounter</code></summary>

During night phases Game rolls encounters for players outside the base, using spawn points from
World and zombie stats (`perception`) from Zombie. Broadcast to the session.

```json
{ "encounterId": "a5c2…", "playerId": 42, "zombieId": 5, "zombieType": "professor" }
```

</details>

<details>
<summary><b>server → client</b> <code>zombie:attack</code></summary>

A tourist zombie hit the player. Game has already called Player `POST /players/{id}/xp` (negative
`delta`) and Resource `POST /resources/players/{id}/steal`; the payload reports what was actually
taken.

```json
{ "encounterId": "a5c2…", "playerId": 42, "damage": 8, "stolenXp": 25, "stolenResources": { "food": 4 } }
```

</details>

<details>
<summary><b>server → client</b> <code>exam:started</code></summary>

A professor zombie encounter: Game called Exam `POST /exams` and the player's status is now
`in_exam`. The client fetches the questions with `GET /exams/{examId}`.

```json
{ "encounterId": "a5c2…", "examId": 17 }
```

</details>

<details>
<summary><b>server → client</b> <code>world:wing_unlocked</code></summary>

Relayed from `world.wing_unlocked` to every active session.

```json
{ "wingId": 4, "name": "Math Wing" }
```

</details>

### Events

<details>
<summary><b>publishes</b> <code>game.action_completed</code> — A timed action ran to completion</summary>

Emitted when an action's timer expires without interruption. `nodeId` is set for gathering
actions in rooms with a resource node.

```json
{ "actionId": "e3f1…", "sessionId": "7a90…", "playerId": 42, "type": "scavenge", "roomId": 3, "nodeId": 12, "completedAt": "2026-09-09T18:09:11Z" }
```

**Consumers:** Resource

</details>

<details>
<summary><b>publishes</b> <code>game.presence_changed</code> — Player connected or disconnected</summary>

```json
{ "playerId": 42, "online": true }
```

**Consumers:** Player

</details>

<details>
<summary><b>consumes</b> <code>resource.gathered</code>, <code>exam.completed</code>, <code>world.wing_unlocked</code></summary>

- `resource.gathered` → emits `action:completed` with the credited amount.
- `exam.completed` → ends the encounter, sets the player back to `idle`, calls Player
  `POST /players/{id}/xp` with the exam reward if `passed`.
- `world.wing_unlocked` → marks the rooms unlocked in Redis, emits `world:wing_unlocked`.

</details>

### Schemas

<details>
<summary>ActionType, Lobby, Session, Action</summary>

```
ActionType { chop_benches | scavenge | clear_room | barricade_room | repair_base }
Lobby      { lobbyId: uuid, hostId: int, players: [int], status: enum(waiting|started) }
Session    { sessionId: uuid, phase: enum(day|night), cycle: int, phaseEndsAt: datetime,
             players: [{ playerId: int, roomId: int, status: enum(idle|busy|in_exam) }] }
Action     { actionId: uuid, playerId: int, type: ActionType, roomId: int,
             status: enum(in_progress|completed|interrupted), durationSeconds: int, completesAt: datetime }
```

</details>

---

## Exam Service

Exams, grading, per-player academic history and achievements.

**Auth:** Exam reads the acting player from `X-Player-Id` set by the gateway; it does not read the
cookie, and treats a request marked `X-Caller: client` as the player's (owner checks apply, internal
routes answer `403`). It calls Player and Zombie through the broker over gRPC (`Broker.Call`) and
publishes `exam.completed` from its outbox with `Broker.Publish`: rows go out in `seq` order and are
marked sent only after the broker stored them; when the broker refuses or is down the relay backs
off 1 s → 30 s. It registers its `grpc_url` (`<container IP>:9083`) with Discovery, so the broker
calls it over gRPC (`broker.v1.Endpoint/Handle`); it consumes no topics. To run Exam alone,
`PLAYER_CLIENT=mock` accepts every player id and `ZOMBIE_CLIENT=mock` serves built-in professor
zombies.

### Endpoints

<details>
<summary><b>POST</b> <code>/exams</code> — Create an exam for an encounter</summary>

**Caller:** internal (Game) · **Auth:** `X-Internal-Key` · **Idempotent:** yes

Picks the subject from the professor zombie (`GET /zombies/{zombieId}` → `subject`), draws 5
questions from the static bank for that subject, and sets a 120 s deadline. The `encounterId` is
stored so a retried call for the same encounter returns the same exam.

The `Idempotency-Key` header (a UUID) is required. It is claimed in the database before any work,
so the same request on two replicas (the broker reroutes calls that carry a key) runs once: while
the first is still running another one answers `409 IDEMPOTENCY_KEY_IN_USE` with `Retry-After: 1`,
afterwards the stored `201` is returned (24 h).

**Request body**

```json
{ "playerId": 42, "zombieId": 5, "encounterId": "a5c2…" }
```

**Responses**

| Code | When |
|---|---|
| `201` | Exam created (or the stored answer for a repeated `Idempotency-Key`) |
| `400 VALIDATION_ERROR` | Missing `Idempotency-Key` or invalid body |
| `404 PLAYER_NOT_FOUND` | No such player |
| `409 IDEMPOTENCY_KEY_IN_USE` | The same `Idempotency-Key` is still being handled; retry after `Retry-After` |
| `422 NOT_A_PROFESSOR` | Zombie has no `subject` |
| `503 SERVICE_UNAVAILABLE` | The broker could not reach Player or Zombie |

```json
// 201
{
  "examId": 17, "playerId": 42, "subject": "math", "expiresAt": "2026-09-09T18:06:11Z",
  "questions": [
    { "questionId": 101, "text": "d/dx of x^2 ?", "options": ["x", "2x", "x^2", "2"] }
  ]
}
```

</details>

<details>
<summary><b>GET</b> <code>/exams/{id}</code> — Fetch an exam's questions</summary>

**Caller:** client · **Auth:** cookie, must be the exam's player · **Idempotent:** —

Correct answers are never included.

**Responses**

| Code | When |
|---|---|
| `200` | Found |
| `404 EXAM_NOT_FOUND` | No such exam or not yours |

```json
// 200
{
  "examId": 17, "playerId": 42, "subject": "math", "expiresAt": "2026-09-09T18:06:11Z",
  "questions": [ { "questionId": 101, "text": "d/dx of x^2 ?", "options": ["x", "2x", "x^2", "2"] } ]
}
```

</details>

<details>
<summary><b>POST</b> <code>/exams/{id}/answers</code> — Submit answers</summary>

**Caller:** client · **Auth:** cookie, must be the exam's player · **Idempotent:** no (409 on repeat)

Grades the exam: `grade = round(correct / total × 10)`, `passed = grade ≥ 5`. Records the result,
checks achievement rules (e.g. all `math` exams passed → `survived_the_pumpkin`), then publishes
`exam.completed`. A submission after `expiresAt` is graded as failed with `grade = 1`.

**Request body**

```json
{ "answers": [ { "questionId": 101, "option": 1 }, { "questionId": 102, "option": 3 } ] }
```

| Field | Type | Rules |
|---|---|---|
| `answers[].questionId` | int | Must belong to this exam |
| `answers[].option` | int | Index into `options` |

**Responses**

| Code | When |
|---|---|
| `200` | Graded |
| `404 EXAM_NOT_FOUND` | No such exam or not yours |
| `409 ALREADY_SUBMITTED` | Already graded |

```json
// 200
{ "examId": 17, "subject": "math", "passed": true, "grade": 8, "correct": 4, "total": 5, "takenAt": "2026-09-09T18:04:11Z" }
```

</details>

<details>
<summary><b>GET</b> <code>/exams/players/{id}</code> — A player's exam history</summary>

**Caller:** client · **Auth:** cookie, `{id}` must equal `sub` · **Idempotent:** —

**Responses**

```json
// 200
[ { "examId": 17, "subject": "math", "passed": true, "grade": 8, "correct": 4, "total": 5, "takenAt": "2026-09-09T18:04:11Z" } ]
```

</details>

<details>
<summary><b>GET</b> <code>/exams/players/{id}/achievements</code> — Unlocked achievements</summary>

**Caller:** client · **Auth:** cookie, `{id}` must equal `sub` · **Idempotent:** —

**Responses**

```json
// 200
[ { "id": "survived_the_pumpkin", "name": "Survived the Pumpkin", "unlockedAt": "2026-09-09T18:04:11Z" } ]
```

</details>

<details>
<summary><b>GET</b> <code>/exams/questions</code> — List the question bank</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

| Query param | Type | Effect |
|---|---|---|
| `subject` | string? | Only questions for this subject |

**Responses**

```json
// 200 — includes the correct answer, so it is never exposed to clients
[ { "questionId": 1, "subject": "math", "text": "d/dx of x^2 ?", "options": ["x", "2x", "x^2", "2"], "correctOption": 1 } ]
```

</details>

<details>
<summary><b>GET</b> <code>/exams/questions/{id}</code> — One question</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `200` | Found; body is the `Question` |
| `404 QUESTION_NOT_FOUND` | No such question |

</details>

<details>
<summary><b>POST</b> <code>/exams/questions</code> — Add a question to the bank</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Request body**

```json
{ "subject": "math", "text": "12 / 4 = ?", "options": ["2", "3", "4", "6"], "correctOption": 1 }
```

| Field | Type | Rules |
|---|---|---|
| `subject` | string | Required |
| `text` | string | Required, ≤ 500 chars |
| `options` | [string] | 2–6 non-empty options |
| `correctOption` | int | Index into `options` |

**Responses**

| Code | When |
|---|---|
| `201` | Created; body is the `Question` |

</details>

<details>
<summary><b>PUT</b> <code>/exams/questions/{id}</code> — Replace a question</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (naturally)

Same body and rules as create. Exams already drawn keep a snapshot of their questions, so editing
the bank never changes an exam in progress or its grade.

**Responses**

| Code | When |
|---|---|
| `200` | Updated; body is the `Question` |
| `404 QUESTION_NOT_FOUND` | No such question |

</details>

<details>
<summary><b>DELETE</b> <code>/exams/questions/{id}</code> — Remove a question</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `204` | Deleted |
| `404 QUESTION_NOT_FOUND` | No such question |

</details>

### Events

<details>
<summary><b>publishes</b> <code>exam.completed</code> — An exam was graded</summary>

Emitted for every graded exam, pass or fail, to the broker topic `exam.completed`. World reacts
only when `passed` is true.

```json
{ "examId": 17, "playerId": 42, "subject": "math", "passed": true, "grade": 8 }
```

**Consumers:** World, Game, Crafting

</details>

### Schemas

<details>
<summary>Exam, ExamResult</summary>

```
Exam       { examId: int, playerId: int, subject: string, expiresAt: datetime,
             questions: [{ questionId: int, text: string, options: [string] }] }
ExamResult { examId: int, subject: string, passed: bool, grade: int, correct: int, total: int, takenAt: datetime }
Question   { questionId: int, subject: string, text: string, options: [string], correctOption: int }   // internal only
```

</details>

---

## World Service

The campus: wings, rooms, resource nodes, zombie spawn points. Geography only — what players build
on it belongs to Base.

**Auth:** World reads the acting player from `X-Player-Id` set by the gateway; it does not read the
cookie, and treats a request marked `X-Caller: client` as the player's (internal routes answer
`403`). It calls no other service. It registers its `grpc_url` (`<container IP>:9084`) and the
topic `exam.completed` with Discovery: the broker calls it over gRPC (`broker.v1.Endpoint/Handle`)
and delivers the topic with `Endpoint.Deliver` (or `POST /internal/events` over HTTP). It publishes
`world.wing_unlocked` from its outbox with `Broker.Publish` (in `seq` order, marked sent only after
the broker stored it, backing off 1 s → 30 s while the broker refuses).

### Endpoints

<details>
<summary><b>GET</b> <code>/world/rooms</code> — List rooms</summary>

**Caller:** client, internal · **Auth:** cookie or `X-Internal-Key` · **Idempotent:** —

| Query param | Type | Effect |
|---|---|---|
| `type` | RoomType? | Filter by room type |
| `wingId` | int? | Filter by wing |
| `unlocked` | bool? | Filter by wing unlock state |

**Responses**

```json
// 200
[
  { "roomId": 1, "name": "FAF Cab", "type": "fafcab", "wingId": 1, "unlocked": true, "resourceNode": null },
  { "roomId": 3, "name": "Lab 204", "type": "laboratory", "wingId": 1, "unlocked": true,
    "resourceNode": { "nodeId": 12, "resourceType": "metal" } }
]
```

</details>

<details>
<summary><b>GET</b> <code>/world/rooms/{id}</code> — One room</summary>

**Caller:** client, internal · **Auth:** cookie or `X-Internal-Key` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `200` | Found |
| `404 ROOM_NOT_FOUND` | No such room |

```json
// 200
{ "roomId": 3, "name": "Lab 204", "type": "laboratory", "wingId": 1, "unlocked": true,
  "resourceNode": { "nodeId": 12, "resourceType": "metal" } }
```

</details>

<details>
<summary><b>GET</b> <code>/world/wings</code> — List wings</summary>

**Caller:** client, internal · **Auth:** cookie or `X-Internal-Key` · **Idempotent:** —

**Responses**

```json
// 200
[
  { "wingId": 1, "name": "Main Building", "unlocked": true, "unlockedBySubject": null },
  { "wingId": 4, "name": "Math Wing", "unlocked": false, "unlockedBySubject": "math" }
]
```

</details>

<details>
<summary><b>GET</b> <code>/world/spawn-points</code> — Zombie spawn points</summary>

**Caller:** internal (Game) · **Auth:** `X-Internal-Key` · **Idempotent:** —

| Query param | Type | Effect |
|---|---|---|
| `roomId` | int? | Only spawn points in this room |

**Responses**

```json
// 200
[ { "pointId": 7, "roomId": 3, "zombieTypes": ["professor", "tourist"] } ]
```

</details>

<details>
<summary><b>GET</b> <code>/world/wings/{id}</code> — One wing</summary>

**Caller:** client, internal · **Auth:** cookie or `X-Internal-Key` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `200` | Found; body is the `Wing` |
| `404 WING_NOT_FOUND` | No such wing |

</details>

<details>
<summary><b>POST</b> <code>/world/wings</code> — Create a wing</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Request body**

```json
{ "name": "Chemistry Wing", "unlocked": false, "unlockedBySubject": "chemistry" }
```

| Field | Type | Rules |
|---|---|---|
| `name` | string | Required, unique |
| `unlocked` | bool? | Default `false` |
| `unlockedBySubject` | string? | Subject whose passed exam unlocks the wing; `null` for none |

**Responses**

| Code | When |
|---|---|
| `201` | Created; body is the `Wing` |
| `409 WING_NAME_TAKEN` | A wing with that name exists |

</details>

<details>
<summary><b>PUT</b> <code>/world/wings/{id}</code> — Replace a wing</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (naturally)

Same body and rules as create. Changing `unlocked` from `false` to `true` publishes
`world.wing_unlocked`, as an exam pass would.

**Responses**

| Code | When |
|---|---|
| `200` | Updated; body is the `Wing` |
| `404 WING_NOT_FOUND` | No such wing |
| `409 WING_NAME_TAKEN` | Another wing has that name |

</details>

<details>
<summary><b>DELETE</b> <code>/world/wings/{id}</code> — Delete a wing</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `204` | Deleted |
| `404 WING_NOT_FOUND` | No such wing |
| `409 WING_NOT_EMPTY` | The wing still has rooms |

</details>

<details>
<summary><b>POST</b> <code>/world/rooms</code> — Create a room</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Request body**

```json
{ "name": "Chem Lab", "type": "laboratory", "wingId": 2, "resourceNode": { "resourceType": "metal" } }
```

| Field | Type | Rules |
|---|---|---|
| `name` | string | Required |
| `type` | RoomType | Required |
| `wingId` | int | Must be an existing wing |
| `resourceNode` | `{ resourceType }`? | Omit or `null` for a room without a gatherable node |

**Responses**

| Code | When |
|---|---|
| `201` | Created; body is the `Room` |
| `404 WING_NOT_FOUND` | No such wing |

</details>

<details>
<summary><b>PUT</b> <code>/world/rooms/{id}</code> — Replace a room</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (naturally)

Same body and rules as create; omitting `resourceNode` removes the room's node.

**Responses**

| Code | When |
|---|---|
| `200` | Updated; body is the `Room` |
| `404 ROOM_NOT_FOUND` | No such room |
| `404 WING_NOT_FOUND` | No such wing |

</details>

<details>
<summary><b>DELETE</b> <code>/world/rooms/{id}</code> — Delete a room</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

Also deletes the room's resource node and spawn points.

**Responses**

| Code | When |
|---|---|
| `204` | Deleted |
| `404 ROOM_NOT_FOUND` | No such room |

</details>

<details>
<summary><b>GET</b> <code>/world/spawn-points/{id}</code> — One spawn point</summary>

**Caller:** internal (Game) · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `200` | Found; body is the `SpawnPoint` |
| `404 SPAWN_POINT_NOT_FOUND` | No such spawn point |

</details>

<details>
<summary><b>POST</b> <code>/world/spawn-points</code> — Create a spawn point</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Request body**

```json
{ "roomId": 3, "zombieTypes": ["professor", "tourist"] }
```

| Field | Type | Rules |
|---|---|---|
| `roomId` | int | Must be an existing room |
| `zombieTypes` | [ZombieType] | Non-empty, no duplicates |

**Responses**

| Code | When |
|---|---|
| `201` | Created; body is the `SpawnPoint` |
| `404 ROOM_NOT_FOUND` | No such room |

</details>

<details>
<summary><b>PUT</b> <code>/world/spawn-points/{id}</code> — Replace a spawn point</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (naturally)

Same body and rules as create.

**Responses**

| Code | When |
|---|---|
| `200` | Updated; body is the `SpawnPoint` |
| `404 SPAWN_POINT_NOT_FOUND` | No such spawn point |
| `404 ROOM_NOT_FOUND` | No such room |

</details>

<details>
<summary><b>DELETE</b> <code>/world/spawn-points/{id}</code> — Delete a spawn point</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `204` | Deleted |
| `404 SPAWN_POINT_NOT_FOUND` | No such spawn point |

</details>

<details>
<summary><b>POST</b> <code>/internal/events</code> — Receive an event delivered by the broker</summary>

**Caller:** the broker · **Auth:** `X-Internal-Key` · **Idempotent:** yes (deduplicated on `eventId`)

Takes one event in the standard [envelope](#envelope). `exam.completed` is applied in one
transaction with its `processed_events` row, and the answer is `200` only after the commit, so a
second delivery (to any replica) is a `duplicate`. Over gRPC the same handler is
`Endpoint.Deliver`, answered with a `DeliveryAck`. `POST /world/internal/events` is the same
handler.

**Responses**

| Code | When |
|---|---|
| `200` | Handled: `outcome` is `processed`, `duplicate` (seen before) or `ignored` (a type World does not handle) |
| `400 VALIDATION_ERROR` | Invalid `exam.completed` envelope (`INVALID_ARGUMENT` over gRPC); the broker dead-letters it |

```json
// 200
{ "eventId": "6f1c0c3e-…", "outcome": "processed" }
```

</details>

### Events

<details>
<summary><b>consumes</b> <code>exam.completed</code> — Unlocks a wing on a pass</summary>

Delivered by the broker (World's topic subscription). If `passed` is true and a wing has
`unlockedBySubject == subject` and is still locked, it is unlocked and `world.wing_unlocked` is
published. Already-unlocked wings make the event a no-op.

</details>

<details>
<summary><b>publishes</b> <code>world.wing_unlocked</code> — A wing became reachable</summary>

Published to the broker topic `world.wing_unlocked`.

```json
{ "wingId": 4, "name": "Math Wing", "roomIds": [14, 15, 16] }
```

**Consumers:** Game, Crafting

</details>

### Schemas

<details>
<summary>RoomType, Room, Wing</summary>

```
RoomType { laboratory | library | canteen | classroom | corridor | fafcab }
Room     { roomId: int, name: string, type: RoomType, wingId: int, unlocked: bool,
           resourceNode: { nodeId: int, resourceType: string }? }
Wing     { wingId: int, name: string, unlocked: bool, unlockedBySubject: string? }
SpawnPoint { pointId: int, roomId: int, zombieTypes: [ZombieType] }
```

</details>

---

## Zombie Service

Zombie definitions: types, stats, abilities, sprites. Read-only at runtime.

**Auth:** Zombie reads the acting player from `X-Player-Id` set by the gateway; it does not read
the cookie, and treats a request marked `X-Caller: client` as the player's. Definitions start empty;
add them with `POST /zombies`. Zombie calls no other service and subscribes to no topic; the broker
calls it over gRPC (`Endpoint.Handle` on port 9085).

### Endpoints

<details>
<summary><b>GET</b> <code>/zombies</code> — List zombie definitions</summary>

**Caller:** internal (Game) · **Auth:** `X-Internal-Key` · **Idempotent:** —

| Query param | Type | Effect |
|---|---|---|
| `type` | ZombieType? | Filter by type |

**Responses**

```json
// 200
[
  { "zombieId": 5, "type": "professor", "name": "Prof. Grosu", "subject": "math", "spriteUrl": "/sprites/prof_grosu.png",
    "stats": { "health": 120, "speed": 1, "attack": 8, "perception": 3 }, "abilities": ["administer_exam"] },
  { "zombieId": 9, "type": "tourist", "name": "Lost Erasmus", "subject": null, "spriteUrl": "/sprites/tourist.png",
    "stats": { "health": 60, "speed": 3, "attack": 5, "perception": 5 }, "abilities": ["steal_xp", "steal_resources", "sprint"] }
]
```

</details>

<details>
<summary><b>GET</b> <code>/zombies/{id}</code> — One zombie definition</summary>

**Caller:** client, internal · **Auth:** cookie or `X-Internal-Key` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `200` | Found |
| `404 ZOMBIE_NOT_FOUND` | No such zombie |

```json
// 200
{ "zombieId": 5, "type": "professor", "name": "Prof. Grosu", "subject": "math", "spriteUrl": "/sprites/prof_grosu.png",
  "stats": { "health": 120, "speed": 1, "attack": 8, "perception": 3 }, "abilities": ["administer_exam"] }
```

</details>

<details>
<summary><b>POST</b> <code>/zombies</code> · <b>PATCH</b> <code>/zombies/{id}</code> · <b>DELETE</b> <code>/zombies/{id}</code> — Manage definitions</summary>

**Caller:** internal (admin) · **Auth:** `X-Internal-Key` · **Idempotent:** —

`POST` takes a full `Zombie` without `zombieId` and returns `201` with it; `PATCH` takes any subset
of its fields and returns `200`; `DELETE` returns `204`. `404 ZOMBIE_NOT_FOUND` for an unknown id.

```json
{ "type": "tourist", "name": "Lost Erasmus", "subject": null, "spriteUrl": "/sprites/tourist.png",
  "stats": { "health": 60, "speed": 3, "attack": 5, "perception": 5 }, "abilities": ["steal_xp", "steal_resources", "sprint"] }
```

</details>

### Schemas

<details>
<summary>ZombieType, Zombie</summary>

```
ZombieType { professor | tourist | dean | janitor }
Zombie     { zombieId: int, type: ZombieType, name: string, subject: string?, spriteUrl: string,
             stats: { health: int, speed: int, attack: int, perception: int },
             abilities: [enum(administer_exam|steal_xp|steal_resources|sprint)] }
```

`subject` is set only for `professor`.

</details>

---

## Resource Service

The resource economy: per-player balances, gathering, spending, a ledger of every change.

Spending is two-phase so a caller that fails after spending can undo it:
**reserve → do the work → commit** (or release). Reservations not committed within `holdSeconds`
(60 by default) are released automatically.

**Auth:** Resource reads the acting player from `X-Player-Id` set by the gateway; it does not read
the cookie, and treats a request marked `X-Caller: client` as the player's. It calls World through
the broker over gRPC (`Broker.Call`; room → node resource types come from `GET /world/rooms/{id}`),
publishes `resource.gathered` from its outbox with `Broker.Publish`, and receives the
`player.registered` and `game.action_completed` topics at `POST /internal/events` (or
`Endpoint.Deliver` on gRPC port 9086), deduplicated on `eventId`.

### Endpoints

<details>
<summary><b>GET</b> <code>/resources/players/{id}</code> — Current balances</summary>

**Caller:** client, internal · **Auth:** cookie (`{id}` = `sub`) or `X-Internal-Key` · **Idempotent:** —

Balances exclude amounts held by open reservations.

**Responses**

| Code | When |
|---|---|
| `200` | Found |
| `404 PLAYER_NOT_FOUND` | No balances for this player (never registered) |

```json
// 200
{ "playerId": 42, "balances": { "wood": 12, "metal": 4, "paper": 7, "food": 20, "textbooks": 2, "chemicals": 0, "electronics": 0 } }
```

</details>

<details>
<summary><b>GET</b> <code>/resources/players/{id}/ledger</code> — Change history</summary>

**Caller:** client · **Auth:** cookie, `{id}` must equal `sub` · **Idempotent:** —

Newest first. `nodeId` records where a resource was gathered.

| Query param | Type | Default |
|---|---|---|
| `limit` | int | 50, max 200 |
| `before` | datetime? | Cursor |

**Responses**

```json
// 200
[
  { "entryId": "d0a1…", "kind": "gathered", "resourceType": "food", "amount": 12, "nodeId": 12, "actionId": "e3f1…", "reservationId": null, "encounterId": null, "at": "2026-09-09T18:09:11Z" },
  { "entryId": "c9f0…", "kind": "spent", "resourceType": "wood", "amount": -10, "nodeId": null, "actionId": null, "reservationId": "5b3e…", "encounterId": null, "at": "2026-09-09T18:01:40Z" }
]
```

</details>

<details>
<summary><b>POST</b> <code>/resources/players/{id}/reservations</code> — Reserve resources for a spend</summary>

**Caller:** internal (Base, Crafting) · **Auth:** `X-Internal-Key` · **Idempotent:** yes

Atomically checks every requested resource against the free balance and holds the amounts. Held
amounts are invisible to other reservations and to `GET /resources/players/{id}`. Either all
resources are reserved or none.

**Request body**

```json
{ "resources": { "wood": 10, "metal": 5 } }
```

| Field | Type | Rules |
|---|---|---|
| `resources` | map<string,int> | Non-empty, every amount ≥ 1 |
| `holdSeconds` | int? | 1-3600, default 60; a saga holds longer |

**Responses**

| Code | When |
|---|---|
| `201` | Reserved |
| `404 PLAYER_NOT_FOUND` | No balances for this player |
| `409 INSUFFICIENT_RESOURCES` | At least one resource short — `message` says which |

```json
// 201
{ "reservationId": "5b3e…", "expiresAt": "2026-09-09T18:02:40Z" }
```

</details>

<details>
<summary><b>POST</b> <code>/resources/reservations/{id}/commit</code> — Finalize a spend</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (naturally — committing twice returns the same result)

Deducts the reserved amounts permanently and writes `spent` ledger entries.

**Responses**

| Code | When |
|---|---|
| `200` | Committed (or already committed) |
| `404 RESERVATION_NOT_FOUND` | No such reservation |
| `409 RESERVATION_RELEASED` | Already released through `DELETE`; reserve again |
| `410 RESERVATION_EXPIRED` | Auto-released when its hold ran out; reserve again |

```json
// 200
{ "playerId": 42, "balances": { "wood": 2, "metal": 0, "paper": 7, "food": 20, "textbooks": 2, "chemicals": 0, "electronics": 0 } }
```

</details>

<details>
<summary><b>DELETE</b> <code>/resources/reservations/{id}</code> — Release a reservation</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (naturally)

Returns held amounts to the free balance. Used by Base/Crafting when the step after reserving fails.

**Responses**

| Code | When |
|---|---|
| `204` | Released (or already released/expired) |
| `404 RESERVATION_NOT_FOUND` | No such reservation |
| `409 ALREADY_COMMITTED` | Cannot release a committed reservation |

</details>

<details>
<summary><b>POST</b> <code>/resources/players/{id}/steal</code> — Tourist zombie theft</summary>

**Caller:** internal (Game) · **Auth:** `X-Internal-Key` · **Idempotent:** yes

Takes `min(requested, free balance)` per resource; never fails for insufficient balance. Writes
`stolen` ledger entries. `encounterId` is recorded on each ledger entry.

**Request body**

```json
{ "resources": { "food": 5, "wood": 3 }, "encounterId": "a5c2…" }
```

| Field | Type | Rules |
|---|---|---|
| `resources` | map<string,int> | Non-empty, every amount ≥ 1 |
| `encounterId` | string | Required; the Game encounter that caused the theft |

**Responses**

| Code | When |
|---|---|
| `200` | Applied |
| `404 PLAYER_NOT_FOUND` | No balances for this player |

```json
// 200
{ "taken": { "food": 4, "wood": 3 } }
```

</details>

<details>
<summary><b>POST</b> <code>/resources/players/{id}/steal/refund</code> — Give back what an encounter stole</summary>

**Caller:** internal (Gateway, compensation of the `tourist-attack` saga) · **Auth:** `X-Internal-Key` · **Idempotent:** yes (naturally)

Returns what the ledger says the encounter took and has not given back, and writes `refunded`
entries. Repeating it, or refunding an encounter that took nothing, changes nothing.

**Request body**

```json
{ "encounterId": "a5c2…" }
```

| Code | When |
|---|---|
| `200` | Applied, or nothing was owed |
| `404 PLAYER_NOT_FOUND` | No balances for this player |

```json
// 200
{ "refunded": { "food": 4, "wood": 3 } }
```

</details>

<details>
<summary><b>POST</b> <code>/internal/events</code> — Receive a broker event</summary>

**Caller:** internal (the broker) · **Auth:** `X-Internal-Key` · **Idempotent:** yes (deduplicated on `eventId`)

Takes one event in the standard [envelope](#envelope), delivered by the broker from the topics
Resource subscribes to (`player.registered`, `game.action_completed`); over gRPC the broker calls
`Endpoint.Deliver` instead, which runs this same route. `200` is sent only once the effect is
committed; `X-Delivery-Attempt` is logged.

**Responses**

| Code | When |
|---|---|
| `200` | `{ "eventId", "status": "handled" \| "duplicate" \| "ignored" }` (the broker acks) |
| `400 VALIDATION_ERROR` | Malformed envelope or payload (the broker dead-letters it) |
| `5xx` | The effect could not be committed (the broker retries) |

</details>

<details>
<summary>Admin CRUD — balances, ledger entries, reservations</summary>

**Caller:** internal (admin, testing) · **Auth:** `X-Internal-Key` · **Idempotent:** —

Raw rows, bypassing the economy rules. Not for use by other services.

| Resource | Routes |
|---|---|
| Balances | `POST`/`GET /resources/balances`, `GET`/`PATCH`/`DELETE /resources/balances/{id}`, `GET /resources/players/{id}/balances` |
| Ledger | `POST`/`GET /resources/ledger`, `GET`/`PATCH`/`DELETE /resources/ledger/{id}` |
| Reservations | `GET /resources/reservations`, `GET`/`PATCH /resources/reservations/{id}`, `GET /resources/players/{id}/reservations` |

</details>

### Events

<details>
<summary><b>consumes</b> <code>game.action_completed</code> — Credits gathered resources</summary>

Only for `chop_benches` (always wood) and `scavenge` (the node's `resourceType`; ignored if
`nodeId` is null). Yield is random in 5–15. Applied at most once per `actionId`; a redelivered
event is a no-op. Publishes `resource.gathered` after crediting.

</details>

<details>
<summary><b>consumes</b> <code>player.registered</code> — Creates zero balances</summary>

</details>

<details>
<summary><b>publishes</b> <code>resource.gathered</code> — Resources were credited for an action</summary>

```json
{ "actionId": "e3f1…", "playerId": 42, "resourceType": "food", "amount": 12, "nodeId": 12 }
```

**Consumers:** Game

</details>

### Schemas

<details>
<summary>LedgerEntry</summary>

```
LedgerEntry { entryId: uuid, kind: enum(gathered|spent|stolen|refunded), resourceType: string, amount: int,
              nodeId: int?, actionId: uuid?, reservationId: uuid?, encounterId: string?, at: datetime }
```

Resource types are open strings; the current set is `wood`, `metal`, `paper`, `food`, `textbooks`,
`chemicals`, `electronics`.

</details>

---

## Base Service

What players have built: base level, facilities, barricades, storage, Kiki.

Every spend follows **reserve (Resource) → apply locally → commit (Resource)**; a failed local
write releases the reservation. Kiki's reward also changes Player, so it is the gateway's
[`spend-for-item` saga](#sagas) instead.

**Costs** (Base's own table):

| Spend | Cost |
|---|---|
| Facility upgrade | per current level (a new facility costs one level): storage `10 wood + 4 metal`, kitchen `8 wood + 2 metal`, workshop `6 wood + 6 metal`, homeroom `12 wood + 4 paper` |
| Barricade | per level being built: `3 wood + 1 metal` |
| Kiki | the `food` sent in the request |

Base `level` is its highest facility level; `storageCapacity` is 100 per storage level. A new base
has only `storage` at level 1.

**Auth:** Base reads the acting player from the `X-Player-Id` header set by the gateway, not from
the cookie, and treats a request marked `X-Caller: client` as the player's. It calls Resource,
World and the gateway's saga coordinator through the broker over gRPC, and receives the
`player.registered` topic from the broker at `POST /internal/events` (or `Endpoint.Deliver` on gRPC
port 9087).

### Endpoints

<details>
<summary><b>GET</b> <code>/base/players/{id}</code> — Base state</summary>

**Caller:** client · **Auth:** cookie, `{id}` must equal `sub` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `200` | Found |
| `404 BASE_NOT_FOUND` | Player never registered |

```json
// 200
{
  "baseId": 8, "playerId": 42, "level": 2, "storageCapacity": 200,
  "facilities": [ { "type": "storage", "level": 2 }, { "type": "kitchen", "level": 1 } ],
  "barricades": [ { "roomId": 1, "level": 3 }, { "roomId": 2, "level": 1 } ]
}
```

</details>

<details>
<summary><b>POST</b> <code>/base/players/{id}/upgrades</code> — Upgrade a facility</summary>

**Caller:** client, internal (Game, for `repair_base`) · **Auth:** cookie (`{id}` = `sub`) or `X-Internal-Key` · **Idempotent:** yes

Cost per facility and level is Base's own table; the response reports what was charged. Max level 5.

**Request body**

```json
{ "facility": "storage" }
```

**Responses**

| Code | When |
|---|---|
| `200` | Upgraded |
| `404 BASE_NOT_FOUND` | Player never registered |
| `409 INSUFFICIENT_RESOURCES` | Resource reservation refused |
| `422 MAX_LEVEL` | Already level 5 |

```json
// 200
{ "facility": "storage", "level": 3, "spent": { "wood": 20, "metal": 8 } }
```

</details>

<details>
<summary><b>POST</b> <code>/base/players/{id}/barricades</code> — Build or reinforce a barricade</summary>

**Caller:** client, internal (Game, for `barricade_room`) · **Auth:** cookie (`{id}` = `sub`) or `X-Internal-Key` · **Idempotent:** yes

Checks the room with World (`GET /world/rooms/{roomId}`, must be `unlocked`), then reserve →
increment level → commit. Max level 3.

**Request body**

```json
{ "roomId": 2 }
```

**Responses**

| Code | When |
|---|---|
| `200` | Built / reinforced |
| `404 BASE_NOT_FOUND` | Player never registered |
| `409 INSUFFICIENT_RESOURCES` | Resource reservation refused |
| `422 ROOM_LOCKED` | Room's wing is locked |
| `422 MAX_LEVEL` | Already level 3 |

```json
// 200
{ "roomId": 2, "level": 2, "spent": { "wood": 6, "metal": 2 } }
```

</details>

<details>
<summary><b>POST</b> <code>/base/players/{id}/kiki/feed</code> — Feed Kiki for a random reward</summary>

**Caller:** client · **Auth:** cookie, `{id}` must equal `sub` · **Idempotent:** yes

Spends the given food via Resource and rolls a reward (30 % chance, drawn from the
`Idempotency-Key`, so a retry rolls the same). Without a reward: reserve → mark Kiki fed → commit.
With one, the food and the item go through the `spend-for-item` saga whose id is the
`Idempotency-Key` (reserve → Player add item → commit), and Kiki is marked fed once it completed. If
Player refuses the item, the coordinator releases the reservation and `409 REWARD_DELIVERY_FAILED`
is returned; nothing was spent.

**Request body**

```json
{ "resourceType": "food", "amount": 3 }
```

**Responses**

| Code | When |
|---|---|
| `200` | Fed; `reward` is null if nothing dropped |
| `202` | The reward saga has not decided yet (`status: "pending"`, `sagaId`, `sagaStatus`, `sagaStep`); repeat with the same key |
| `409 INSUFFICIENT_RESOURCES` | Not enough food |
| `409 REWARD_DELIVERY_FAILED` | Player refused or did not answer; nothing was spent |
| `409 IDEMPOTENCY_KEY_REUSED` | The key already started another saga |
| `422 KIKI_NOT_HUNGRY` | Fed within the last 10 minutes |

```json
// 200
{ "spent": { "food": 3 }, "reward": { "itemId": "energy_drink", "quantity": 1 } }
```

</details>

<details>
<summary><b>GET</b> <code>/base/players</code> — List all bases</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Responses**

```json
// 200
[ { "baseId": 8, "playerId": 42, "level": 2, "storageCapacity": 200, "facilities": [ … ], "barricades": [ … ] } ]
```

</details>

<details>
<summary><b>POST</b> <code>/base/players</code> — Create a starting base</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (naturally)

Does the same as consuming `player.registered`. Creating a base that already exists returns it
unchanged.

**Request body**

```json
{ "playerId": 42 }
```

**Responses**

| Code | When |
|---|---|
| `201` | Created |
| `200` | Already existed |

Body: the `Base`.

</details>

<details>
<summary><b>DELETE</b> <code>/base/players/{id}</code> — Delete a player's base</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `204` | Deleted, with its facilities and barricades |
| `404 BASE_NOT_FOUND` | No base for this player |

</details>

<details>
<summary><b>POST</b> <code>/internal/events</code> (also <code>/base/internal/events</code>) — Receive a broker event</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (deduplicated on `eventId`)

Takes one event in the standard [envelope](#envelope), delivered by the broker from the topics Base
subscribes to. `200` acks it, a `4xx` dead-letters it, a `5xx` has it retried.

**Responses**

```json
// 200 — status is processed, duplicate (eventId seen before) or ignored (type Base does not consume)
{ "eventId": "6f1c0c3e-…", "status": "processed" }
```

</details>

### Events

<details>
<summary><b>consumes</b> <code>player.registered</code> — Creates the starting base</summary>

FAF Cab (`roomId` 1) at level 1, storage 100, no barricades.

</details>

### Schemas

<details>
<summary>Facility, Base</summary>

```
Facility { storage | kitchen | workshop | homeroom }
Base     { baseId: int, playerId: int, level: int, storageCapacity: int,
           facilities: [{ type: Facility, level: int }],
           barricades: [{ roomId: int, level: int }] }
```

</details>

---

## Crafting Service

Recipes and crafting. Output items are delivered into the Player Service inventory.

A player's level for `available` is the higher of Player's `GET /players/{id}` and the last
`player.leveled_up` seen. Unlocked wings are global: once World reports a wing, every player has it.

**Auth:** Crafting reads the acting player from the `X-Player-Id` header set by the gateway, not
the cookie, and treats a request marked `X-Caller: client` as the player's. It calls Player and the
gateway's saga coordinator through the broker over gRPC, and receives the `player.leveled_up`, `exam.completed` and
`world.wing_unlocked` topics from the broker at `POST /internal/events` (or `Endpoint.Deliver` on
gRPC port 9088).

### Endpoints

<details>
<summary><b>GET</b> <code>/crafting/recipes</code> — List recipes with availability</summary>

**Caller:** client · **Auth:** cookie · **Idempotent:** —

`available` is computed for `sub` from the player's level (`GET /players/{id}`), passed subjects
and unlocked wings (both tracked locally from consumed events).

**Responses**

```json
// 200
[
  { "recipeId": 1, "name": "Barricade Kit", "inputs": { "wood": 4, "metal": 2 },
    "output": { "itemId": "barricade_kit", "name": "Barricade Kit", "quantity": 1 },
    "requires": {}, "available": true },
  { "recipeId": 5, "name": "Exam Cheat Sheet", "inputs": { "paper": 3, "wood": 1 },
    "output": { "itemId": "cheat_sheet", "name": "Exam Cheat Sheet", "quantity": 2 },
    "requires": { "level": 3, "subject": "math" }, "available": false }
]
```

</details>

<details>
<summary><b>POST</b> <code>/crafting/crafts</code> — Craft a recipe</summary>

**Caller:** client · **Auth:** cookie · **Idempotent:** yes

Flow: check availability → the gateway's [`spend-for-item` saga](#sagas), whose id is the
`Idempotency-Key` (Resource reserve → Player add item → Resource commit) → write the craft record,
`craftId` = the saga id. The answer follows the saga's failed step: `reserve` → `409
INSUFFICIENT_RESOURCES`, `deliver` → `409 DELIVERY_FAILED` (the coordinator released the
reservation, no craft record is written). A retry with the same key finds the same saga.

**Request body**

```json
{ "recipeId": 1 }
```

**Responses**

| Code | When |
|---|---|
| `201` | Crafted and delivered |
| `202` | The saga has not decided yet (`status: "pending"`, `sagaId`, `sagaStatus`, `sagaStep`); repeat with the same key |
| `403 RECIPE_LOCKED` | Requirements not met |
| `404 RECIPE_NOT_FOUND` | No such recipe |
| `409 INSUFFICIENT_RESOURCES` | Resource reservation refused |
| `409 DELIVERY_FAILED` | Player refused or did not answer; nothing was spent |
| `409 IDEMPOTENCY_KEY_REUSED` | The key already started another saga |
| `503 SERVICE_UNAVAILABLE` | The saga coordinator or its database is down; nothing was started |

```json
// 201
{ "craftId": "f4e2…", "recipeId": 1, "itemId": "barricade_kit", "quantity": 1, "status": "completed" }
```

</details>

<details>
<summary><b>GET</b> <code>/crafting/recipes/{id}</code> — One recipe</summary>

**Caller:** client, internal · **Auth:** cookie or `X-Internal-Key` · **Idempotent:** —

`available` is included when a player is known, computed as in the list.

**Responses**

| Code | When |
|---|---|
| `200` | Found; body is the `Recipe` |
| `404 RECIPE_NOT_FOUND` | No such recipe |

</details>

<details>
<summary><b>POST</b> <code>/crafting/recipes</code> — Create a recipe</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

**Request body**

```json
{ "name": "Barricade Kit", "inputs": { "wood": 4, "metal": 2 },
  "output": { "itemId": "barricade_kit", "name": "Barricade Kit", "quantity": 1 },
  "requires": { "level": 2 } }
```

| Field | Type | Rules |
|---|---|---|
| `name` | string | Required |
| `inputs` | map<string,int> | Non-empty, every amount ≥ 1 |
| `output` | `{ itemId, name, quantity }` | All required, `quantity` ≥ 1; `itemId` must exist in Player's catalogue |
| `requires` | `{ level?, subject?, wingId? }` | Optional; `level` ≥ 1 |

**Responses**

| Code | When |
|---|---|
| `201` | Created; body is the `Recipe` without `available` |

</details>

<details>
<summary><b>PUT</b> <code>/crafting/recipes/{id}</code> — Replace a recipe</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (naturally)

Same body and rules as create.

**Responses**

| Code | When |
|---|---|
| `200` | Updated; body is the `Recipe` |
| `404 RECIPE_NOT_FOUND` | No such recipe |

</details>

<details>
<summary><b>DELETE</b> <code>/crafting/recipes/{id}</code> — Delete a recipe</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** —

Past craft records keep their `recipeId`.

**Responses**

| Code | When |
|---|---|
| `204` | Deleted |
| `404 RECIPE_NOT_FOUND` | No such recipe |

</details>

<details>
<summary><b>GET</b> <code>/crafting/crafts</code> — The player's craft history</summary>

**Caller:** client · **Auth:** cookie · **Idempotent:** —

Newest first.

**Responses**

```json
// 200
[ { "craftId": "f4e2…", "playerId": 42, "recipeId": 1, "itemId": "barricade_kit", "quantity": 1,
    "status": "completed", "createdAt": "2026-09-09T18:04:11Z" } ]
```

</details>

<details>
<summary><b>GET</b> <code>/crafting/crafts/{id}</code> — One of the player's crafts</summary>

**Caller:** client · **Auth:** cookie · **Idempotent:** —

**Responses**

| Code | When |
|---|---|
| `200` | Found; body is the `Craft` |
| `404 CRAFT_NOT_FOUND` | No such craft, or it belongs to another player |

</details>

<details>
<summary><b>POST</b> <code>/internal/events</code> (also <code>/crafting/internal/events</code>) — Receive a broker event</summary>

**Caller:** internal · **Auth:** `X-Internal-Key` · **Idempotent:** yes (deduplicated on `eventId`)

Takes one event in the standard [envelope](#envelope), delivered by the broker from the topics
Crafting subscribes to. `200` acks it, a `4xx` dead-letters it, a `5xx` has it retried.

**Responses**

```json
// 200 — status is processed, duplicate (eventId seen before) or ignored (type Crafting does not consume)
{ "eventId": "6f1c0c3e-…", "status": "processed" }
```

</details>

### Events

<details>
<summary><b>consumes</b> <code>player.leveled_up</code>, <code>exam.completed</code>, <code>world.wing_unlocked</code></summary>

Each updates the per-player unlock state used to compute `available`:
`player.leveled_up` → level, `exam.completed` (passed) → subjects, `world.wing_unlocked` → wings.

</details>

### Schemas

<details>
<summary>Recipe, Craft</summary>

```
Recipe { recipeId: int, name: string, inputs: map<string,int>,
         output: { itemId: string, name: string, quantity: int },
         requires: { level: int?, subject: string?, wingId: int? }, available: bool }
Craft  { craftId: uuid, playerId: int, recipeId: int, itemId: string, quantity: int,
         status: enum(completed), createdAt: datetime }
```

</details>

---

## Event summary

| Event | Payload | Producer | Consumers |
|---|---|---|---|
| `player.registered` | `{ playerId, username }` | Player | Base, Resource |
| `player.leveled_up` | `{ playerId, level }` | Player | Crafting |
| `game.action_completed` | `{ actionId, sessionId, playerId, type, roomId, nodeId?, completedAt }` | Game | Resource |
| `game.presence_changed` | `{ playerId, online }` | Game | Player |
| `resource.gathered` | `{ actionId, playerId, resourceType, amount, nodeId }` | Resource | Game |
| `exam.completed` | `{ examId, playerId, subject, passed, grade }` | Exam | World, Game, Crafting |
| `world.wing_unlocked` | `{ wingId, name, roomIds }` | World | Game, Crafting |
