# Crafting as a saga: what it should do

`POST /crafting/crafts` changes data in **three databases** (Resource, Player, Crafting). The Lab 5
contract says such a change is a **saga coordinated by the gateway**, not a chain of direct calls.
This file describes what Crafting is expected to do, how it differs from what runs today, and how to
check it. Sources: `global/docs/communication.md` (Sagas, Crafting Service, Resource Service) and
`LAB5.md` section 6.

## 1. What runs today and what is expected

| | Today (`kahoots-crafting-service:4`, Lab 4 build) | Expected (Lab 5) |
|---|---|---|
| Who orchestrates | Crafting calls Resource and Player itself, one after another | The gateway's saga coordinator, started by Crafting |
| Saga row in `gateway-db` | none (`GET /sagas` shows nothing for a craft) | one `spend-for-item` saga per craft |
| Failure in step 2 | Crafting has to release the reservation itself | The coordinator runs the compensation, newest step first |
| Crafting service crashes midway | Reservation is left until it expires, item state unclear | Another gateway replica finishes or undoes the saga |
| Retry with the same `Idempotency-Key` | handled inside Crafting only | the saga id is the key, so the coordinator returns the first outcome |

Observed today (2026-12-02, one `Craft Recipe`, one `request_id`): `GET /players/{id}` → Resource call
(201) → `POST /players/{id}/inventory/items` **404** → fallback `POST /players/{id}/inventory` 201 →
Resource call (200) → `item crafted` → `201`. No call to `/sagas` anywhere.

## 2. Participants and what each writes

| Service | Database | Write |
|---|---|---|
| Resource | `resource-db` | reserve (hold), then commit (spend) the recipe's inputs; release on undo |
| Player | `player-db` | add the output item to the inventory |
| Crafting | `crafting-db` | the craft record (not a saga step, see 5) |
| Gateway | `gateway-db` | every saga state change, before the next step |

## 3. The saga: `spend-for-item`

| # | Step | Service call | Compensation | Notes |
|---|---|---|---|---|
| 1 | `reserve` | Resource `POST /resources/players/{id}/reservations`, hold 900 s | `release` (`DELETE` the reservation) | refused with 409 if any resource is short; nothing is held |
| 2 | `deliver` | Player `POST /players/{id}/inventory` with `Idempotency-Key` | none: **pivot** | after this step nothing is undone |
| 3 | `commit` | Resource `POST /resources/reservations/{id}/commit` | none | retried until it succeeds |

Rules every step follows: it is idempotent under its `Idempotency-Key`; it answers 4xx only when it
changed nothing; `5xx`, timeout, `429` or no instance are retried after 1, 2, 4 ... s, up to 5 attempts.

## 4. How Crafting starts it

Through the broker, as `/call/gateway/sagas/spend-for-item` (gRPC `Broker.Call`, or HTTP
`POST {broker}/call/gateway/sagas/spend-for-item?wait=8`). The broker allows it as it is: `/call/{service}/{path}`
works for any service registered with Discovery, and the gateway registers as `gateway`. It passes
`Idempotency-Key`, `X-Player-Id`, `Content-Type` and `Accept` on, puts its own `X-Internal-Key`, and
returns the gateway's answer unchanged (status, body, plus `X-Upstream-Instance`). Headers:

```
X-Internal-Key: <internal key>
Idempotency-Key: <UUID>          # becomes the saga id
```
```json
{ "playerId": 42, "resources": { "wood": 4, "metal": 2 }, "itemId": "barricade_kit", "quantity": 1 }
```

Keep `wait` **below the broker's deadline**: a call lasts at most `TASK_TIMEOUT_MS` (10 s by default,
`BROKER_TASK_TIMEOUT_MS` in compose), and the gateway accepts `wait` up to 20. With `wait=10` the
broker can cut the call off (`504 GATEWAY_TIMEOUT`) just before the gateway answers. The saga is not
lost then: it runs on, and the same key finds it again.

The body comes from the recipe: `resources` = `inputs`, `itemId` and `quantity` = `output`, `playerId` =
the `X-Player-Id` header. Use the client's `Idempotency-Key` as the saga key when it is a UUID, so a
retried craft finds the same saga.

## 5. Expected flow

```
client ──POST /crafting/crafts──► gateway ──► Crafting
                                              1. check availability (level, wings, recipe exists)
                                              2. POST /sagas/spend-for-item  ──► gateway coordinator ──► gateway-db
                                                      reserve  ─► Resource      (hold 900 s)
                                                      deliver  ─► Player        (pivot)
                                                      commit   ─► Resource      (spend, ledger)
                                              3. saga answered 200 completed
                                              4. write the craft record (craftId derived from the saga id)
                                              5. 201 { craftId, recipeId, itemId, quantity, status: "completed" }
```

Writing the craft record after the saga is deliberate: it is Crafting's own local write, so it needs
no compensation. If Crafting dies between 3 and 4, the client retries with the same key, the
coordinator returns the same completed saga, and the record is written once (use the saga id as the
craft id so the insert is idempotent).

## 6. Mapping the saga's answer to Crafting's answer

| Saga answer | Meaning | Crafting answers |
|---|---|---|
| `200`, `status: completed` | all three steps ran | write the record, `201` |
| `409`, failed step `reserve` | Resource refused (not enough resources); nothing held | `409 INSUFFICIENT_RESOURCES` |
| `409`, failed step `deliver` | Player refused; the reservation was released (compensated) | `409 DELIVERY_FAILED`, nothing was spent |
| `202`, `running`, `compensating` or `stuck` | no decision yet | `202` with the saga id; the client or an operator follows `GET /sagas/{id}` (a stuck saga is continued with `POST /sagas/{id}/retry`) |
| `409 IDEMPOTENCY_KEY_REUSED` | the key started another saga | `409` to the client, ask for a new key |
| `503` | `gateway-db` is down, or the broker has no healthy `gateway` instance | `503`, nothing was started |
| `504` from the broker | the call outlived the broker's deadline; the saga may exist | same as `202`: ask `GET /sagas/{id}` with the key used as id, then answer |

Map on `error.step` of the saga (`reserve` or `deliver`), not on the exact code text: the coordinator
reports the refusing service's status (for example `HTTP_422`).

## 7. What the log of one craft should look like

`GET {{baseUrl}}/sagas/{id}` (internal key) returns the saga with its `log`:

```
reserve  running  done
deliver  running  calling
deliver  running  done
commit   running  calling
commit   running  done          status: completed
```

and, when the item is refused:

```
reserve  running       done
deliver  running       calling
deliver  running       refused  (HTTP_422)
reserve  compensating  undone   status: compensated
```

## 8. How to check it

1. Send `Crafting Service` -> `Crafts` -> `Craft Recipe` (after `Auth (run first)` and
   `Give Resources (admin)`).
2. `Craft Saga - Latest Sagas`, then `Craft Saga - Log`. A new `spend-for-item` saga with this craft's
   `playerId` and `barricade_kit` must be there. **If the newest saga is older than the craft, Crafting
   is not using the saga yet.**
3. Compare `GET /resources/players/{id}/balances` (inputs spent) and `GET /players/{id}/inventory`
   (output +1) before and after.
4. Send it again with the same `Idempotency-Key`: the same saga is returned, nothing is spent twice.
5. Craft a recipe the player cannot afford: `409 INSUFFICIENT_RESOURCES`, no saga log entry past `reserve`.

## 9. What has to change in the Crafting service

Not in this repository (`services/crafting-service` is a separate repo, image
`mixam052/kahoots-crafting-service`, currently tag `4`).

1. Replace the direct Resource and Player calls in the craft handler with one call to
   `/call/gateway/sagas/spend-for-item` (section 4).
2. Map the answer as in section 6; keep the availability check before the saga.
3. Write the craft record after a `200`, keyed by the saga id.
4. Drop the `POST /players/{id}/inventory/items` attempt. Player serves `/inventory`, and the
   coordinator already calls that route with the idempotency key.
5. Publish a new image (for example `:5`) and set `CRAFTING_SERVICE_TAG` in `global/docker-compose.yml`.

Base's Kiki reward (`POST /base/players/{id}/kiki/feed`) is listed for the same saga and needs the same
change.
