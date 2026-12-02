# Lab 4 (Breaking and Brokering): demo steps

One section per grade of `PAD_LAB_4_V1.pdf`, cumulative. Every step names the request of the **All Services**
collection to send (the link opens its file; in Postman it is in the folder named in front of it) and what you
should see. Variables: `baseUrl` (gateway, 8080), `discoveryUrl` (8089), `brokerUrl` (8091), `brokerGrpcUrl`
(8092, gRPC), `prometheusUrl` (9090), `grafanaUrl` (3001). Internal requests send `X-Internal-Key: changeme`.

| Grade | Task | Section |
|---|---|---|
| 2 | Message broker in a new language, repository and workflow | [Grade 2](#grade-2-the-broker-repository-and-workflow) |
| 3 | README, architecture diagram, Postman collections up to date | [Grade 3](#grade-3-readme-diagram-and-postman) |
| 4 | Endpoint to download the logs of the system | [Grade 4](#grade-4-download-the-logs-of-the-system) |
| 5 | Dockerized broker, gateway calls through it, load balancing and circuit breaker moved to it | [Grade 5](#grade-5-calls-through-the-broker) |
| 6 | Subscriber queues for gateway-to-service calls, topic queues for events | [Grade 6](#grade-6-subscriber-and-topic-queues) |
| 7 | Thread-per-request, endpoint listing the topics | [Grade 7](#grade-7-thread-per-request-and-the-topic-list) |
| 8 | gRPC between services, gateway routes removed | [Grade 8](#grade-8-grpc-and-hidden-routes) |
| 9 | Durable queues, dead letter channel and its endpoint | [Grade 9](#grade-9-durable-queues-and-dead-letters) |
| 10 | High availability, load-based balancing, Grafana + Prometheus | [Grade 10](#grade-10-high-availability-load-and-monitoring) |

## Before you start

```powershell
cd global
docker compose pull
docker compose up -d
docker compose ps        # wait until everything is healthy
```

1. Send [Broker Health Check](../collections/All%20Services/Broker/Broker%20Health%20Check.request.yaml) `All Services/Broker/Broker Health Check` and [Discovery Health Check](../collections/All%20Services/Service%20Discovery/Discovery%20Health%20Check.request.yaml) `All Services/Service Discovery/Discovery Health Check`: both answer `200`.
2. Send [Broker Status](../collections/All%20Services/Broker/Broker%20Status.request.yaml) `All Services/Broker/Broker Status`: public, answers `200` with the broker's load as `active_tasks / max_concurrent_tasks`.

## Grade 2: the broker repository and workflow

> Create a Message Broker using a language that was not used in your previous services. Set up the GitHub
> repository and workflow properly, as with the Gateway and Service Discovery.

The broker is written in Dart (`broker/`, repository `CamusMessageBroker`).

```powershell
gh run list -R TimurCravtov/CamusMessageBroker -L 5       # test, commit-message-check, lab-release ran
git -C services/broker ls-files .github/workflows          # the workflow files
```

Expect green runs of the test workflow and the workflow files in `.github/workflows/`.

## Grade 3: README, diagram and Postman

> Modify your README and architecture diagram to show the new component. Make sure your Postman collections
> are up to date.

1. Open `broker/README.md` and `docs/architecture.png` (global): the broker sits between the gateway and the services.
2. This collection is the Postman part: the **Broker** folder holds every broker request (HTTP and gRPC), the
   **Operations** folder the logs and metrics requests, **Service Discovery** the registry requests.

## Grade 4: download the logs of the system

> Create an endpoint to be able to download logs from the system.

1. Send [Download Logs (last 15 min)](../collections/All%20Services/Operations/Logs/Download%20Logs%20%28last%2015%20min%29.request.yaml) `All Services/Operations/Logs/Download Logs (last 15 min)` (`GET {{baseUrl}}/logs`, `X-Internal-Key`): the lines of every
   instance merged by time, as NDJSON. The headers `X-Logs-Sources` and `X-Logs-Missing` say which instances answered.
2. Send [One Request Through Every Service](../collections/All%20Services/Operations/Logs/One%20Request%20Through%20Every%20Service.request.yaml) `All Services/Operations/Logs/One Request Through Every Service`: the lines of one `request_id` across the gateway, the broker
   and the service.
3. Send [Time Window and Limit](../collections/All%20Services/Operations/Logs/Time%20Window%20and%20Limit.request.yaml) `All Services/Operations/Logs/Time Window and Limit` and [Warnings and Errors of Base (last hour)](../collections/All%20Services/Operations/Logs/Warnings%20and%20Errors%20of%20Base%20%28last%20hour%29.request.yaml) `All Services/Operations/Logs/Warnings and Errors of Base (last hour)`: the `since`,
   `until`, `level`, `service` and `limit` filters.
4. Each service serves its own lines on `GET /internal/logs`: [Gateway Own Lines (internal)](../collections/All%20Services/Operations/Logs/Gateway%20Own%20Lines%20%28internal%29.request.yaml) `All Services/Operations/Logs/Gateway Own Lines (internal)`,
   [Broker Own Lines (internal)](../collections/All%20Services/Operations/Logs/Broker%20Own%20Lines%20%28internal%29.request.yaml) `All Services/Operations/Logs/Broker Own Lines (internal)`, [Discovery Own Lines (internal)](../collections/All%20Services/Operations/Logs/Discovery%20Own%20Lines%20%28internal%29.request.yaml) `All Services/Operations/Logs/Discovery Own Lines (internal)`,
   [Base Own Lines (internal)](../collections/All%20Services/Operations/Logs/Base%20Own%20Lines%20%28internal%29.request.yaml) `All Services/Operations/Logs/Base Own Lines (internal)`, [Crafting Own Lines (internal)](../collections/All%20Services/Operations/Logs/Crafting%20Own%20Lines%20%28internal%29.request.yaml) `All Services/Operations/Logs/Crafting Own Lines (internal)`.
5. Send [Logs Without Key (404)](../collections/All%20Services/Operations/Logs/Logs%20Without%20Key%20%28404%29.request.yaml) `All Services/Operations/Logs/Logs Without Key (404)`: without the key the gateway answers `404`, as if the route did not exist.

## Grade 5: calls through the broker

> Dockerize and publish the broker. Move service-to-service communication from the gateway to the broker. Move the
> load balancing and circuit breakers from the gateway to the broker.

1. `docker compose ps` shows the `broker` container, started from the image published on Docker Hub.
2. **The gateway calls the broker.** Send [Crafting Through Gateway (send several times)](../collections/All%20Services/Service%20Discovery/Load%20Balancing/Crafting%20Through%20Gateway%20%28send%20several%20times%29.request.yaml) `All Services/Service Discovery/Load Balancing/Crafting Through Gateway (send several times)`
   and [Base Through Gateway (send several times)](../collections/All%20Services/Service%20Discovery/Load%20Balancing/Base%20Through%20Gateway%20%28send%20several%20times%29.request.yaml) `All Services/Service Discovery/Load Balancing/Base Through Gateway (send several times)`: the answer carries `X-Upstream-Instance`.
   Then send [Metrics (Prometheus)](../collections/All%20Services/Broker/Metrics%20%28Prometheus%29.request.yaml) `All Services/Broker/Metrics (Prometheus)`: `broker_calls_total` went up for the service you called.
3. **Same call straight at the broker.** [Call Crafting Recipes](../collections/All%20Services/Broker/Requests%20%28call%20a%20service%29/Call%20Crafting%20Recipes.request.yaml) `All Services/Broker/Requests (call a service)/Call Crafting Recipes` and
   [Call With Query String](../collections/All%20Services/Broker/Requests%20%28call%20a%20service%29/Call%20With%20Query%20String.request.yaml) `All Services/Broker/Requests (call a service)/Call With Query String` forward to one instance of the service.
4. **Round-robin.** Send [Call Base Players (send several times)](../collections/All%20Services/Broker/Requests%20%28call%20a%20service%29/Call%20Base%20Players%20%28send%20several%20times%29.request.yaml) `All Services/Broker/Requests (call a service)/Call Base Players (send several times)` several times: the
   `X-Upstream-Instance` header changes between the replicas.
5. **Circuit breaker.** Stop one replica of `base` (name from `docker compose ps`) and keep sending the request above: after 3
   failures within the window the broker logs `circuit breaker tripped` and reports the instance to Discovery
   ([Healthy Base Instances](../collections/All%20Services/Service%20Discovery/Registry/Healthy%20Base%20Instances.request.yaml) `All Services/Service Discovery/Registry/Healthy Base Instances` no longer lists it); the calls keep succeeding on the other replica.
   The report Discovery receives is [Report Failure (circuit breaker)](../collections/All%20Services/Service%20Discovery/Registry/Report%20Failure%20%28circuit%20breaker%29.request.yaml) `All Services/Service Discovery/Registry/Report Failure (circuit breaker)`.
6. **Refusals.** [Call Without Key (401)](../collections/All%20Services/Broker/Requests%20%28call%20a%20service%29/Call%20Without%20Key%20%28401%29.request.yaml) `All Services/Broker/Requests (call a service)/Call Without Key (401)` answers `401`,
   [Call Invalid Service Name (400)](../collections/All%20Services/Broker/Requests%20%28call%20a%20service%29/Call%20Invalid%20Service%20Name%20%28400%29.request.yaml) `All Services/Broker/Requests (call a service)/Call Invalid Service Name (400)` `400`,
   [Call Unregistered Service (503)](../collections/All%20Services/Broker/Requests%20%28call%20a%20service%29/Call%20Unregistered%20Service%20%28503%29.request.yaml) `All Services/Broker/Requests (call a service)/Call Unregistered Service (503)` `503`, and
   [Call With Short Deadline (X-Timeout-Ms)](../collections/All%20Services/Broker/Requests%20%28call%20a%20service%29/Call%20With%20Short%20Deadline%20%28X-Timeout-Ms%29.request.yaml) `All Services/Broker/Requests (call a service)/Call With Short Deadline (X-Timeout-Ms)` `504` when the deadline passes.

## Grade 6: subscriber and topic queues

> Subscriber-based queues for gateway-to-service communication (the gateway knows the services). Topic-based queues for
> service-to-service communication (services fire events without knowing who is interested). Services register the
> topics they are interested in with Service Discovery.

1. **Subscriber queues.** Every call in Grade 5 goes through one bounded queue per target service; the broker lets a call
   out only when an instance has room (`max_concurrent_tasks`). The queue is bounded (`REQUEST_QUEUE_MAX`): a full queue
   answers `429` with `Retry-After`. Watch the *Request queue depth* panel in Grafana (Grade 10) while you send calls.
2. **Topics in the registration.** Send [Register With Topics and gRPC URL](../collections/All%20Services/Operations/Discovery%20%28Lab%204%29/Register%20With%20Topics%20and%20gRPC%20URL.request.yaml) `All Services/Operations/Discovery (Lab 4)/Register With Topics and gRPC URL` (it registers a
   `demo` instance with `topics` and a `grpc_url`), then [List Services With Topics](../collections/All%20Services/Operations/Discovery%20%28Lab%204%29/List%20Services%20With%20Topics.request.yaml) `All Services/Operations/Discovery (Lab 4)/List Services With Topics`: the
   instance is listed with its topics.
3. **Publish without knowing the consumer.** Send [Publish Event](../collections/All%20Services/Broker/Events%20%28topic%20queues%29/Publish%20Event.request.yaml) `All Services/Broker/Events (topic queues)/Publish Event` (`POST /topics/exam.completed/events`):
   `202` once the event is stored. The broker fans it out to one queue per subscriber of the topic.
4. [Publish Same Event Again (duplicate)](../collections/All%20Services/Broker/Events%20%28topic%20queues%29/Publish%20Same%20Event%20Again%20%28duplicate%29.request.yaml) `All Services/Broker/Events (topic queues)/Publish Same Event Again (duplicate)`: the same `eventId` is accepted (`202`) and enqueues nothing.
5. [Publish Invalid Topic (400)](../collections/All%20Services/Broker/Events%20%28topic%20queues%29/Publish%20Invalid%20Topic%20%28400%29.request.yaml) `All Services/Broker/Events (topic queues)/Publish Invalid Topic (400)` and [Publish Type Not Matching Topic (400)](../collections/All%20Services/Broker/Events%20%28topic%20queues%29/Publish%20Type%20Not%20Matching%20Topic%20%28400%29.request.yaml) `All Services/Broker/Events (topic queues)/Publish Type Not Matching Topic (400)`
   answer `400`: the topic must be `<service>.<event>` and the event `type` must equal it.
6. Clean up: [Deregister Demo](../collections/All%20Services/Operations/Discovery%20%28Lab%204%29/Deregister%20Demo.request.yaml) `All Services/Operations/Discovery (Lab 4)/Deregister Demo`.

## Grade 7: thread-per-request and the topic list

> Thread-per-request architecture in the broker. An endpoint to fetch the topics available from the broker.

1. **Thread-per-request.** The broker runs every upstream call and delivery attempt on its own isolate
   (`CONCURRENCY_MODEL=isolate_per_request`, the default; `inline` runs them on the main one). Set
   `CONCURRENCY_MODEL=inline` to compare. `broker/tool/bench_executors.dart` benchmarks both models.
2. **Topic list.** Send [List Topics](../collections/All%20Services/Broker/Events%20%28topic%20queues%29/List%20Topics.request.yaml) `All Services/Broker/Events (topic queues)/List Topics` (`GET /topics`): every topic with its producers, subscribers,
   queue depth, in-flight count and published total. Publish an event with [Publish Event](../collections/All%20Services/Broker/Events%20%28topic%20queues%29/Publish%20Event.request.yaml) `All Services/Broker/Events (topic queues)/Publish Event` and send
   it again: the published total went up.

## Grade 8: gRPC and hidden routes

> Upgrade service-to-service communication to gRPC instead of REST. Remove all routes that must not be user available
> from the gateway.

1. **gRPC into the broker.** In the **Broker / gRPC (port 8092)** folder send [Call Crafting Recipes](../collections/All%20Services/Broker/gRPC%20%28port%208092%29/Call%20Crafting%20Recipes.request.yaml) `All Services/Broker/gRPC (port 8092)/Call Crafting Recipes`:
   status `200`, the answering `instance`, and the `body` in base64 (the request's script decodes it into the Postman Console).
   [Call Base Players](../collections/All%20Services/Broker/gRPC%20%28port%208092%29/Call%20Base%20Players.request.yaml) `All Services/Broker/gRPC (port 8092)/Call Base Players` shows the instance changing between replicas.
2. **gRPC statuses instead of HTTP ones.** [Call Invalid Service Name (INVALID_ARGUMENT)](../collections/All%20Services/Broker/gRPC%20%28port%208092%29/Call%20Invalid%20Service%20Name%20%28INVALID_ARGUMENT%29.request.yaml) `All Services/Broker/gRPC (port 8092)/Call Invalid Service Name (INVALID_ARGUMENT)` answers
   `INVALID_ARGUMENT` and [Call Unregistered Service (UNAVAILABLE)](../collections/All%20Services/Broker/gRPC%20%28port%208092%29/Call%20Unregistered%20Service%20%28UNAVAILABLE%29.request.yaml) `All Services/Broker/gRPC (port 8092)/Call Unregistered Service (UNAVAILABLE)` `UNAVAILABLE`.
3. **Publish over gRPC.** [Publish Event](../collections/All%20Services/Broker/gRPC%20%28port%208092%29/Publish%20Event.request.yaml) `All Services/Broker/gRPC (port 8092)/Publish Event` answers `duplicate: false`,
   [Publish Same Event Again (duplicate)](../collections/All%20Services/Broker/gRPC%20%28port%208092%29/Publish%20Same%20Event%20Again%20%28duplicate%29.request.yaml) `All Services/Broker/gRPC (port 8092)/Publish Same Event Again (duplicate)` `duplicate: true`, and
   [Publish Invalid Version (INVALID_ARGUMENT)](../collections/All%20Services/Broker/gRPC%20%28port%208092%29/Publish%20Invalid%20Version%20%28INVALID_ARGUMENT%29.request.yaml) `All Services/Broker/gRPC (port 8092)/Publish Invalid Version (INVALID_ARGUMENT)` `INVALID_ARGUMENT`.
4. **The broker calls services over gRPC.** An instance that registers a `grpc_url` is called with `Endpoint.Handle`; see
   [Register With Topics and gRPC URL](../collections/All%20Services/Operations/Discovery%20%28Lab%204%29/Register%20With%20Topics%20and%20gRPC%20URL.request.yaml) `All Services/Operations/Discovery (Lab 4)/Register With Topics and gRPC URL`. The gateway itself calls the broker over gRPC.
5. **Hidden routes.** Service-to-service endpoints (`/<prefix>/internal/...`) answer `404` to everyone at the gateway, and
   [Logs Without Key (404)](../collections/All%20Services/Operations/Logs/Logs%20Without%20Key%20%28404%29.request.yaml) `All Services/Operations/Logs/Logs Without Key (404)` shows `/logs` answering `404` without the key. Send
   [List Without Key (401)](../collections/All%20Services/Service%20Discovery/Registry/List%20Without%20Key%20%28401%29.request.yaml) `All Services/Service Discovery/Registry/List Without Key (401)` to see Discovery refusing a call without the key.

## Grade 9: durable queues and dead letters

> Reliable delivery through durable queues. A dead letter channel for messages deemed unsendable. An endpoint to fetch the
> messages in the dead letter channel.

1. **Durable queues.** With `STORAGE=log` the broker appends every event to `events.log` and rebuilds its queues and dead
   letters on restart. Publish with [Publish Event](../collections/All%20Services/Broker/Events%20%28topic%20queues%29/Publish%20Event.request.yaml) `All Services/Broker/Events (topic queues)/Publish Event`, then:

   ```powershell
   docker compose restart broker
   ```

   Send [List Topics](../collections/All%20Services/Broker/Events%20%28topic%20queues%29/List%20Topics.request.yaml) `All Services/Broker/Events (topic queues)/List Topics` again: the topic, its queue depth and its published total survived.
2. **Reliable delivery.** A `5xx` or a timeout from the subscriber is retried after 1 s, 2 s, 4 s ... 30 s, preferring another
   instance; while the subscriber has no usable instance the event waits in its durable queue without using up attempts.
3. **Dead letter channel.** An event is dead-lettered when the subscriber answers a `4xx` (other than `408`/`429`), after
   `MAX_DELIVERY_ATTEMPTS` (5) failed deliveries, or when no one subscribes to its topic. Send
   [List Dead Letters](../collections/All%20Services/Broker/Dead%20Letters/List%20Dead%20Letters.request.yaml) `All Services/Broker/Dead Letters/List Dead Letters` (`GET /dead-letters`): newest first, each with the full envelope, the `reason`
   (`max_attempts`, `rejected` or `no_subscribers`) and the last attempt.
4. **Filters and paging.** [Dead Letters of a Topic (filtered)](../collections/All%20Services/Broker/Dead%20Letters/Dead%20Letters%20of%20a%20Topic%20%28filtered%29.request.yaml) `All Services/Broker/Dead Letters/Dead Letters of a Topic (filtered)` (`topic`, `reason`, `limit`),
   [Dead Letters Next Page](../collections/All%20Services/Broker/Dead%20Letters/Dead%20Letters%20Next%20Page.request.yaml) `All Services/Broker/Dead Letters/Dead Letters Next Page` (`after` is the `next_after` cursor) and
   [Dead Letters Invalid Reason (400)](../collections/All%20Services/Broker/Dead%20Letters/Dead%20Letters%20Invalid%20Reason%20%28400%29.request.yaml) `All Services/Broker/Dead Letters/Dead Letters Invalid Reason (400)` (`400` for an unknown reason).

## Grade 10: high availability, load and monitoring

> Service high availability in the broker (after the circuit breaker trips on an instance, the request is rerouted to
> another instance). Load balancing that uses the service load as a parameter. Grafana + Prometheus (or ELK) to monitor the
> services.

1. **Reroute.** Keep a replica of `base` stopped as in Grade 5 and send
   [Call Base Players (send several times)](../collections/All%20Services/Broker/Requests%20%28call%20a%20service%29/Call%20Base%20Players%20%28send%20several%20times%29.request.yaml) `All Services/Broker/Requests (call a service)/Call Base Players (send several times)`: a call that hits the failing instance is
   retried on the next healthy one within the deadline, and the response header `X-Reroutes` says how many other instances
   were tried. Only requests that are safe to repeat are rerouted (`GET`/`HEAD`/`OPTIONS`, or a request with an
   `Idempotency-Key`).
2. **Load as a routing parameter.** Start the broker with `LB_STRATEGY=least_load` (in `global/.env`, then
   `docker compose up -d broker`): it picks the instance with the lowest
   `(broker_in_flight + discovery_active_tasks) / max_concurrent_tasks`. Send
   [List All Instances](../collections/All%20Services/Service%20Discovery/Registry/List%20All%20Instances.request.yaml) `All Services/Service Discovery/Registry/List All Instances`: each instance carries the `load` Discovery read from its `/status`.
   Repeat the Grade 5 calls: the instances with less load answer more often.
3. **Prometheus.** [Prometheus Targets](../collections/All%20Services/Operations/Metrics/Prometheus%20Targets.request.yaml) `All Services/Operations/Metrics/Prometheus Targets`: every service and replica is `up`.
   [Prometheus Calls per Second](../collections/All%20Services/Operations/Metrics/Prometheus%20Calls%20per%20Second.request.yaml) `All Services/Operations/Metrics/Prometheus Calls per Second` charts `broker_calls_total` per service and result. The raw metrics
   of each service: [Gateway Metrics](../collections/All%20Services/Operations/Metrics/Gateway%20Metrics.request.yaml) `All Services/Operations/Metrics/Gateway Metrics`, [Metrics (Prometheus)](../collections/All%20Services/Broker/Metrics%20%28Prometheus%29.request.yaml) `All Services/Broker/Metrics (Prometheus)`,
   [Discovery Metrics](../collections/All%20Services/Operations/Metrics/Discovery%20Metrics.request.yaml) `All Services/Operations/Metrics/Discovery Metrics`, [Base Metrics](../collections/All%20Services/Operations/Metrics/Base%20Metrics.request.yaml) `All Services/Operations/Metrics/Base Metrics`, [Crafting Metrics](../collections/All%20Services/Operations/Metrics/Crafting%20Metrics.request.yaml) `All Services/Operations/Metrics/Crafting Metrics`.
4. **Grafana.** [Grafana Health](../collections/All%20Services/Operations/Metrics/Grafana%20Health.request.yaml) `All Services/Operations/Metrics/Grafana Health` answers `ok`; then open http://localhost:3001 and the *Kahoot overview*
   dashboard (`monitoring/grafana/dashboards/kahoot-overview.json`) while you send the requests above: *Calls / s*,
   *Failed calls*, *Open breakers*, *Call latency p95 / p50*, *Request queue depth*, *Reroutes and rejected (429)*,
   *Instance load* and *Dead letters*.
5. **Logs.** The same data as text: [Download Logs (last 15 min)](../collections/All%20Services/Operations/Logs/Download%20Logs%20%28last%2015%20min%29.request.yaml) `All Services/Operations/Logs/Download Logs (last 15 min)` (Grade 4).
