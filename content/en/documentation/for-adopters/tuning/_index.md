---
title: Tuning
description: How to configure the EDC Runtime to reach out better performances
weight: 80
---

<!-- TOC -->
  * [State Machines](#state-machines)
    * [Settings](#settings)
    * [How to tune them](#how-to-tune-them)
    * [State machine nuances](#state-machine-nuances)
    * [Lease duration](#lease-duration)
    * [Task-based state machine (NATS)](#task-based-state-machine-nats)
    * [Known limitations](#known-limitations)
  * [Concurrent protocol requests](#concurrent-protocol-requests)
    * [Outgoing requests](#outgoing-requests)
    * [Database connections](#database-connections)
    * [DID resolution](#did-resolution)
    * [Credential service](#credential-service)
    * [Finding the limit](#finding-the-limit)
  * [Policy evaluation](#policy-evaluation)
  * [JSON (de)serialization](#json-deserialization)
  * [JVM memory](#jvm-memory)
<!-- TOC -->

Out of the box the EDC provides a set of default configurations that aim to find a good balance for performances.
The extensibility nature of the EDC permits the user to configure it deeply.

We will explain how these settings can be fine-tuned.

## State Machines
At the core of the EDC there is the [`State Machine`](../../for-contributors/runtime/programming-primitives.md#1-state-machines) 
concept. In the most basic runtimes as Connector or IdentityHub there are some of them, and they can be configured 
properly.

### Settings
The most important settings for configuring a state machine are:
- `state-machine.iteration-wait`
  - the time that the state machine will pass before fetching the next batch of entities to process in the case in the
    last iteration there was no processing; Otherwise no wait is applied.
- `state-machine.batch-size`
  - how many entities are fetched from the store for processing by the connector instance. The entities are locked
    pessimistically against mutual access, so for the time of the processing no other connector instances can read
    the same entities.
- `send.retry.limit`
  - how many times a failing process execution can be tried before failure.
- `send.retry.base-delay.ms`
  - how many milliseconds have to pass before the first retry after a failure. Next retries are calculated with an
    exponential function (e.g. if the first delay is 10ms)

### How to tune them

By default, on every iteration 20 entities (`state-machine.batch-size`) are fetched and leased by the runtime to be processed.
If no entity is processed in a whole iteration by default the state machine will wait for 1000 milliseconds (`state-machine.batch-size`)
until the next iteration.
If at least one entity is processed in an iteration, there's no wait time before the next iteration.

So, for example reducing the `state-machine.batch-size` will mean that the state
machine will be more reactive, and increasing the `state-machine.batch-size` will mean that more entities will be processed
in the same iteration. Please note that increasing `batch-size` too much could bring to longer iteration time and that 
reducing `iteration-wait` too much will make the iterations will be less efficient, as the fetch and lease (see, database interaction)
operation will happen more often.

If tweaking the settings doesn't give you a performance boost, you can achieve them through horizontal scaling.

### State machine nuances

How to tune them depends on the nature of the state machine, but let's list the most important state machines and explain
what they do, this will help out in tune them appropriately.

The setting need to be constructed this way:
`edc.<state machine name>.<setting>`.
So, for example, `edc.negotiation.provider.state-machine.batch-size` configures the batch size for the negotiation provider
state machine.

#### Control-plane

- `negotiation.consumer`: handles the contract negotiations from a consumer perspective
- `negotiation.provider`: handles the contract negotiations from a provider perspective
- `transfer`: handles the transfer processes

these state machines manages interactions with the counter-parties in the negotiation and transfer protocols. It's good
practice to have them reactive to permit quick handshakes.

_tuning suggestion:_ \
`state-machine.iteration-wait`: in the order of 100/1000 milliseconds \
`state-machine.batch-size` in the order of 10/100 \

- `policy.monitor`: evaluates policies for ongoing transfers

this state machine ensures that the policies of ongoing transfers are still valid. It's not necessary to have it run in
the order of milliseconds, given that in real world policies can last different days or months, so having some seconds but
also minutes as delay in evaluating them shouldn't be an issue (if it is in your use case, please tune accordingly!)

 _tuning suggestion:_ \
`state-machine.iteration-wait`: in the order of 30/60 minutes (translated in ms) \
`state-machine.batch-size` in the order of 10/100 \

### Lease duration

When several connector replicas share the same database, an entity is leased by the replica that processes it. If the
processing lasts longer than the lease, the lease expires and the entity is processed again, by another replica or by
the same one. The lease must then last longer than the slowest processing step, including the HTTP timeouts and the
retries of a protocol message.

| Setting                                        | Default |
|------------------------------------------------|---------|
| `edc.transfer.state-machine.lease-duration`    | `PT60S` |
| `edc.negotiation.state-machine.lease-duration` | `PT60S` |
| `edc.policy.monitor.lease-duration`            | `PT60S` |

### Task-based state machine (NATS)

Instead of polling the store, the transfer processes and the contract negotiations can be driven by tasks published to
NATS JetStream for every state change (see [Task-based State Machines](../control-plane/task-based-state-machines/_index.md)).
The settings above about iterations and batches don't apply to it; the following ones do:

- **Workers:** a subscriber handles the messages it fetches with `edc.nats.tp.subscriber.workers` /
  `edc.nats.cn.subscriber.workers` workers (default 1), i.e. the number of messages handled concurrently. With a single
  worker, a slow counter-party delays all the tasks behind it on that replica.
- **Prefetch:** a subscriber holds at most `workers + prefetch` messages, with `edc.nats.tp.subscriber.prefetch` /
  `edc.nats.cn.subscriber.prefetch` (default 10), and fetches again once half of them are completed, up to
  `edc.nats.tp.subscriber.batch-size` / `edc.nats.cn.subscriber.batch-size` messages per fetch (default 100). The
  messages held by a replica can't be taken by another one, so keep the prefetch small.
- **Database connections:** a worker holds a database connection while it makes the remote call of a task. Size the
  datasource pool for the workers of both subscribers (transfer processes and contract negotiations), on top of the
  API traffic.
- **Retries:** a retryable failure is delivered again after `edc.transfer.send.retry.base-delay.ms` /
  `edc.negotiation.send.retry.base-delay.ms` (default 1000), doubled at every delivery, up to
  `edc.transfer.send.retry.limit` / `edc.negotiation.send.retry.limit` (default 7), as on the poll-based state
  machine. There is no maximum delay: a high limit leads to very long delays.
- **Streams and consumers:** the ones created by the subscribers (`edc.nats.tp.subscriber.autocreate`,
  `edc.nats.cn.subscriber.autocreate`) are meant for testing: memory storage, limits retention and the server
  defaults. In production, provision them with persistent storage and the following settings:
  - `MaxAckPending`: size it for the tasks that can wait at the same time. A task waiting for a retry delay counts
    toward it, and the limit is shared by all the replicas, which use the same durable consumer. When it is reached,
    new tasks are not delivered until some delays expire. It must also cover the `workers + prefetch` messages held by
    every replica.
  - Ack wait: the subscriber marks the messages it holds as in progress at a third of the ack wait, so the ack wait
    does not need to cover the processing time.
- **Task store:** the default in-memory task store does not work with several replicas: use the SQL task store
  (`task-store-sql`).

### Known limitations

The accepted limitations of both state machines, their impact and how to mitigate them are listed in
[State Machines Known Limitations](../control-plane/state-machines/_index.md).

## Concurrent protocol requests

Two limits decide how many protocol requests (catalog, negotiation and transfer messages) a runtime handles at the same
time: how many requests it can send to a counter-party, and how many database connections it can use while answering
them. Their defaults suit a runtime that hosts one participant. A runtime that hosts many participants, or that talks
to a few counter-parties that each host many, usually needs higher values.

### Outgoing requests

Protocol messages are sent asynchronously through a shared HTTP client, which limits the requests running at the same
time. Further requests wait in a queue until a running one completes.

| Setting                                 | Default | Description                                                     |
|-----------------------------------------|---------|-----------------------------------------------------------------|
| `edc.http.client.max.requests`          | `64`    | asynchronous requests running at the same time, to all hosts    |
| `edc.http.client.max.requests.per.host` | `5`     | asynchronous requests running at the same time, to the same host |

The host is the counter-party's protocol endpoint, not the participant. All the participants hosted by the same
counter-party runtime share one host. Likewise, a runtime that hosts many participants sends the requests of all of
them through the same limits. With the default, at most 5 protocol requests go from one runtime to another at a time,
whatever the number of participants on either side.

_tuning suggestion:_ raise `edc.http.client.max.requests.per.host` when many requests go to the same counter-party
runtime, e.g. catalog requests from many consumer participants, or negotiations and transfers driven by the state
machines in parallel. Keep `edc.http.client.max.requests` at or above it. A higher limit moves the load to the
counter-party: it must have the CPU and the database connections to answer that many requests at once.

Synchronous calls, e.g. to the Secure Token Service or to resolve DIDs, are not affected by these limits.

### Database connections

Each data source has its own connection pool, configured with `edc.datasource.<name>.pool.*` (e.g.
`edc.datasource.default.pool.connections.max-total`):

| Setting                         | Default | Description                              |
|---------------------------------|---------|------------------------------------------|
| `pool.connections.max-total`    | `8`     | connections open at the same time        |
| `pool.connections.max-idle`     | `4`     | idle connections kept open               |
| `pool.connections.min-idle`     | `1`     | idle connections opened in advance       |

A connection is held for the whole transaction:

- **Negotiation and transfer messages:** handling an incoming message runs in one transaction. That includes validating
  the counter-party's token, which makes remote calls (DID resolution, the presentation request to the counter-party's
  credential service), so the connection is held during those calls too.
- **Catalog requests:** the token is validated first, and the connection is held only while the datasets are queried
  and their policies evaluated.

So `max-total` also caps the incoming protocol requests handled at the same time. Other requests wait for a free
connection.

_tuning suggestion:_ size `max-total` for the concurrent requests you expect, plus the state machines' batches or the
NATS subscribers' workers (see [Task-based state machine (NATS)](#task-based-state-machine-nats)), and
check that the database's own connection limit (e.g. PostgreSQL's `max_connections`) covers `max-total` times the
number of replicas, for every data source that points at it.

Keep `max-idle` close to `max-total`. With the default of 4, the pool closes the connections beyond 4 whenever the
load dips and opens new ones at the next burst; opening a PostgreSQL connection costs CPU on both sides. In a load
test at 60 negotiations per second, setting `max-idle` to `max-total` saved PostgreSQL about a third of its CPU.

{{% alert title="Note" color="primary" %}}
Settings are also read from environment variables, which are lowercased with `_` replaced by `.`. A key that contains
`-`, such as `pool.connections.max-total`, cannot be written that way: set it in the configuration file, or pass it
under its original name, e.g. through a Kubernetes `ConfigMap` used with `envFrom`.
{{% /alert %}}

### DID resolution

Validating a counter-party's token needs its DID document, and validating its credentials needs the issuers' ones. The
resolved documents are kept in a cache:

| Setting                         | Default  | Description                                                                    |
|---------------------------------|----------|--------------------------------------------------------------------------------|
| `edc.did.resolver.cache.size`   | `50`     | DID documents kept, least recently used evicted first; `0` disables the cache |
| `edc.did.resolver.cache.expiry` | `300000` | how long (in milliseconds) a resolved document is kept                        |

All the participants hosted by a runtime share the cache. A miss resolves the document over HTTP, synchronously, on the
thread that handles the protocol request. When the runtime's participants talk to more counter-parties than the cache
holds, documents are evicted before they are used again and nearly every request resolves a DID. In a load test with 99
counter-parties at 40 negotiations per second, the default cache raised the median negotiation time from about 1 s to
11 s, and a cache of 1000 entries brought it back.

_tuning suggestion:_ size `edc.did.resolver.cache.size` above the number of DIDs (counter-parties and credential
issuers) the hosted participants talk to. The expiry bounds how long a changed DID document, e.g. after a key rotation,
goes unnoticed.

The `did:web` documents are fetched with their own limits, so that a slow or unreachable host can't hold the request for
long:

| Setting                             | Default   | Description                                                                              |
|-------------------------------------|-----------|------------------------------------------------------------------------------------------|
| `edc.iam.did.web.timeout.call`      | `PT5S`    | maximum duration of one request for a DID document, connecting and reading included (ISO-8601) |
| `edc.iam.did.web.retries.max`       | `1`       | retries of a request that failed with a connection error or a `5xx` answer                |
| `edc.iam.did.web.response.size.max` | `1048576` | maximum size of a DID document, in bytes                                                  |

With the defaults, resolving an unreachable DID takes at most about 11 s (two attempts and the backoff between them).
The verification then fails as retryable, so the counter-party gets `503` and sends the message again later (see
[Reliable Messaging](../control-plane/_index.md#reliable-messaging)).

### Credential service

With DCP, every incoming protocol message, on the provider and on the consumer side, is verified with a presentation
query to the credential service of the counter-party. A credential service such as the IdentityHub therefore serves
the protocol traffic of all the participants it hosts, and its own limits cap the connectors that talk to them: with
its default pool of 8 database connections, an IdentityHub hosting the participants of a busy connector became the
limit of the whole platform in a load test.

_tuning suggestion:_ size the credential service's database pool (`edc.datasource.default.pool.connections.*` of the
IdentityHub) like the connector's, and scale it with the connector's protocol traffic.

The presentation query has its own limits:

| Setting                                        | Default    | Description                                                                  |
|------------------------------------------------|------------|------------------------------------------------------------------------------|
| `edc.iam.credentialservice.timeout.call`       | `PT10S`    | maximum duration of a presentation query, connecting and reading included (ISO-8601) |
| `edc.iam.credentialservice.retries.max`        | `0`        | retries of a presentation query that failed with a connection error           |
| `edc.iam.credentialservice.response.size.max`  | `10485760` | maximum size of a presentation query response, in bytes                       |

A query that times out fails as retryable (`503`), and the counter-party sends its message again. Raise the timeout if
the counter-parties' credential services are known to answer slowly, e.g. with many or large credentials.

### Finding the limit

When throughput stops growing with the load while the CPU still has room, one of these limits is usually the cause:

- **Outgoing requests:** a thread dump shows as many `OkHttp <counter-party URL>` threads as
  `edc.http.client.max.requests.per.host`, each waiting for a response.
- **Database connections:** the database shows `max-total` connections from the runtime, most of them
  `idle in transaction` in PostgreSQL's `pg_stat_activity`.
- **NATS workers:** a thread dump shows all the `NatsSubscriber` worker threads of a subscriber busy, most of them
  waiting for a remote call (a protocol message to the counter-party, a data plane signaling call). Raise
  `edc.nats.*.subscriber.workers`, and the datasource pool with it.
- **DID resolution:** a thread dump shows request threads in `WebDidResolver.resolve`, called from
  `DidResolverRegistryImpl.resolveCachedDocument`: the DID cache is too small.
- **Credential service:** a thread dump of the connector shows request threads waiting in
  `DefaultCredentialServiceClient.sendRequest`; the cause is on the credential service, e.g. its request threads
  waiting in `CommonsConnectionPool.getConnection` (pool too small) or in `DriverManagerConnectionFactory.create`
  (connections reopened, `max-idle` too low).
- **JSON buffer pool:** the CPU grows with the load but the throughput does not, and profiles or thread dumps show
  threads in `ConcurrentLinkedDeque` methods called from Jackson's `RecyclerPool`: see
  [JSON (de)serialization](#json-deserialization).

If the CPU is used up instead, add replicas, each with CPU of its own: replicas that share the same cores with each
other and with the database only add threads competing for them.

{{% alert title="Note" color="primary" %}}
Tracing has a cost under load: exporting the spans of every request, and storing them in the tracing backend, took
several cores in a load test, and latencies under overload were 3 to 5 times higher with tracing enabled. Measure
throughput with tracing disabled, or sampled, and account for its cost when sizing.
{{% /alert %}}

## Incoming request size

The runtime does not limit the size of the requests it receives: it reads and parses the whole body of a request, and
expands it as JSON-LD, before handling it. Limit the request body size where the runtime is exposed, e.g. on the ingress
or the API gateway, for the protocol and the management endpoints. Protocol messages are a few kilobytes, so the default
of the NGINX ingress controller (`nginx.ingress.kubernetes.io/proxy-body-size`, 1 MB) leaves plenty of room for them.
The management endpoints may need a higher limit if they receive large requests, e.g. big policies or batches.

## Policy evaluation

Policies can use CEL expressions, which are registered in a store. A runtime keeps the registered expressions in memory
and compiles each one once:

| Setting                       | Default | Description                                                          |
|-------------------------------|---------|----------------------------------------------------------------------|
| `edc.policy.cel.cache.ttl.ms` | `5000`  | how long the registered expressions are kept before being read again |

Expressions created, updated or deleted through the same runtime apply immediately; changes made through another
replica apply within the TTL. `0` reads the expressions from the store on every policy evaluation, which is costly for
a catalog with many offers: every offer's policy is evaluated.

_tuning suggestion:_ keep the default, or raise it when expressions rarely change and every policy evaluation counts.
Lower it only if the other replicas must see changes sooner.

## JSON (de)serialization

The runtime reads and writes JSON through Jackson, e.g. the SQL stores (de)serialize the JSON columns of every row they
read. Each parser and generator takes its buffers from a pool:

| Setting                  | Default   | Description                                                                 |
|--------------------------|-----------|-----------------------------------------------------------------------------|
| `edc.json.recycler.pool` | `default` | how the buffers of the JSON parsers and generators are recycled (see below) |

- `default`: Jackson's default pool, a queue shared by all the threads.
- `hybrid`: one set of buffers per platform thread, and a shared pool split in stripes for virtual threads.

The shared queue becomes a point of contention when many threads (de)serialize at once. A catalog request reads the
policies of all the contract definitions, e.g. about 70,000 JSON values for 10,000 policies. In a load test with
`hybrid` against `default`:

| Concurrent catalog requests | Requests/s, `default` → `hybrid` | p50 latency, `default` → `hybrid` |
|-----------------------------|----------------------------------|-----------------------------------|
| 10                          | 23.4 → 26.8                      | 420 → 362 ms                      |
| 20                          | 22.7 → 31.3                      | 883 → 612 ms                      |

At 20 concurrent requests, `hybrid` used about 30% less CPU per request. Contract negotiations and transfer processes,
which (de)serialize much less at once, were not affected.

_tuning suggestion:_ use `hybrid` when the runtime serves concurrent catalog requests over many offers, or when the
CPU grows with the load while the throughput doesn't.

## JVM memory

In a container, the JVM sizes its maximum heap at 25% of the container's memory limit by default. Raise it with
`-XX:MaxRAMPercentage` (e.g. `JDK_JAVA_OPTIONS=-XX:MaxRAMPercentage=50`), and leave room for the memory outside the
heap: metaspace, threads, direct buffers.

Check that the JVM sees the container's limit, with the same image:

- `java -XshowSettings:system -version` prints the memory limit the JVM detected;
- `java -XX:+PrintFlagsFinal -version | grep MaxHeapSize` prints the heap it would use.

{{% alert title="Warning" color="warning" %}}
Some JDK builds don't detect the container's limit on hosts whose kernel has no cgroup v1 memory support: they report
"System not containerized" and size the heap from the host's memory, so the container ends up OOM-killed under load.
This was observed with Temurin 24.0.2; Temurin 25 detects the limit.
{{% /alert %}}

