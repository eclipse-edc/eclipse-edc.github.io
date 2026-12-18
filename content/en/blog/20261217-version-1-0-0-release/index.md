---
title: Eclipse Dataspace Components 1.0.0 Released
date: 2026-12-17
description: >
  EDC 1.0.0 is out: a consolidated architecture, official Docker images, versioned database migrations,
  configuration-driven features and a hardened protocol stack. This post outlines what changed since 0.18,
  what was removed, and how to migrate.
---

We are happy to announce **Eclipse Dataspace Components 1.0.0**, the first major release of the project. It completes
the [path to Version 1]({{< ref "/blog/20260306-version-1-release" >}}) announced earlier this year, and the
[1.0.0 release candidates]({{< ref "/blog/20260907-version-1-rc1-release" >}}).

As announced, 1.0.0 is **not a Long-Term Support release**. It follows the same release and
[deprecation policy](https://github.com/eclipse-edc/docs/tree/main/developer/decision-records/2024-05-27-maturity-levels-deprecation-policy)
as every other version. Starting with 1.0.0, the project provides an upgrade path for the database schema
(see [Database migrations](#versioned-database-migrations)).

<!-- TOC -->
  * [Highlights](#highlights)
  * [Major changes](#major-changes)
    * [Consolidated SPI and library modules](#consolidated-spi-and-library-modules)
    * [Boot system moved to Runtime-Metamodel](#boot-system-moved-to-runtime-metamodel)
    * [Configuration-driven features](#configuration-driven-features)
    * [Versioned database migrations](#versioned-database-migrations)
    * [Docker images](#docker-images)
    * [Multi-participant control plane](#multi-participant-control-plane)
    * [Robust state machines](#robust-state-machines)
    * [Jackson 3](#jackson-3)
  * [New features](#new-features)
    * [Connector](#connector)
    * [IdentityHub and IssuerService](#identityhub-and-issuerservice)
    * [Security hardening](#security-hardening)
  * [Removals](#removals)
    * [Renamed settings and APIs](#renamed-settings-and-apis)
  * [Migration guide](#migration-guide)
    * [1. Update the build](#1-update-the-build)
    * [2. Select features in the configuration](#2-select-features-in-the-configuration)
    * [3. Migrate the database](#3-migrate-the-database)
    * [4. Update API clients](#4-update-api-clients)
    * [5. Update the data plane integration](#5-update-the-data-plane-integration)
    * [6. Review renamed and removed settings](#6-review-renamed-and-removed-settings)
  * [Thank you](#thank-you)
<!-- TOC -->

---

## Highlights

- **Ready-to-run Docker images** for the control plane, IdentityHub and IssuerService, plus a migration image for each
  of them.
- **Versioned SQL migrations** with Flyway replace the Schema Bootstrapper.
- **Configuration-driven features**: a single distribution contains all major capabilities. `edc.feature.*` settings
  select which of them are loaded.
- **Consolidated modules**: about 45 SPI modules and 43 library modules are merged into a small set of coarse-grained
  modules.
- **Stable APIs**: Management API `v4` and `v5` are stable, and the IdentityHub Identity API is now `v1`. Management API
  `v3` has been removed.
- **Multi-participant control plane**: resources are scoped to a participant context throughout, and new APIs manage
  partners, dataspace profiles and DCP scopes.
- **Data Plane Signaling**: the control plane implements the
  [Data Plane Signaling](https://projects.eclipse.org/proposals/eclipse-data-plane-signaling) specification. The
  built-in data plane framework has been removed.
- **Security hardening** across DSP, DCP and the verifiable credential stack, verified against the DSP, DCP and DPS TCKs.

---

## Major changes

### Consolidated SPI and library modules

The module structure of the Connector has been flattened (see the decision records on
[SPI](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-06-18-spi-module-consolidation)
and
[lib](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-06-18-lib-module-consolidation)
module consolidation):

| Kind | 1.0.0 modules                                                       |
|------|---------------------------------------------------------------------|
| SPI  | `core-spi`, `control-plane-spi`, `decentralized-claims-spi`         |
| lib  | `core-lib`, `control-plane-lib`, `jsonld-lib`, `dsp-lib`, `jws2020-lib` |

The `dataspace-protocol-spi` has been inlined into `control-plane-spi`, and the data-plane SPIs have been removed
entirely.

### Configuration-driven features

Extensions can now be bound to a *feature* through new attributes of the `@Extension` annotation: `featureKey`,
`featureValue` and `loadAsDefault`. An extension that is bound to a feature is loaded only if the feature is
configured with its value, or if `loadAsDefault` is `true`. An unknown value makes the runtime fail at startup. See the
[conditional dependency resolution](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-11-24-conditional-dependency-resolution)
decision record.

| Feature key                 | Values                      | Selects                                       |
|-----------------------------|-----------------------------|-----------------------------------------------|
| `edc.feature.persistence`   | `postgres`                  | the SQL stores (Connector, IdentityHub, IssuerService) |
| `edc.feature.vault`         | `hashicorp`                 | the HashiCorp Vault                           |
| `edc.feature.statemachine`  | `polling` (default), `task` | the polling or task-based (NATS) state machine |
| `edc.feature.events`        | `nats`                      | publishing events to NATS                     |
| `edc.feature.nats.auth`     | `nkey`                      | NKey authentication for NATS                  |
| `edc.feature.observability` | `true`                      | the Micrometer metrics                        |
| `edc.feature.keypairs`      | `transit`                   | HashiCorp Vault Transit key pairs (IdentityHub) |

### Versioned database migrations

Every component now ships versioned, plain-SQL migration scripts (`migrations/<component>/V1.0.0__init.sql`), applied
with [Flyway](https://github.com/flyway/flyway) by a short-lived container before the runtime starts. The scripts are
attached to every GitHub release as `<component>-migrations-<version>.tar.gz`. The Schema Bootstrapper and
`edc.sql.schema.autocreate` have been **removed**. See the
[database migrations](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-12-07-database-migrations)
decision record.

### Docker images

EDC now publishes official images to GHCR for `linux/amd64` and `linux/arm64`. They are based on the Eclipse Temurin
JRE on Alpine and run as a non-root user:

| Runtime image                            | Migration image                                     |
|------------------------------------------|-----------------------------------------------------|
| `ghcr.io/eclipse-edc/controlplane`       | `ghcr.io/eclipse-edc/controlplane-migrations`       |
| `ghcr.io/eclipse-edc/identityhub`        | `ghcr.io/eclipse-edc/identityhub-migrations`        |
| `ghcr.io/eclipse-edc/issuerservice`      | `ghcr.io/eclipse-edc/issuerservice-migrations`      |

The runtime images contain the new **all-in-one BOMs** (`controlplane-all-in-one`, `identityhub-all-in-one`,
`issuerservice-all-in-one`) and are configured through environment variables, for example
`EDC_FEATURE_PERSISTENCE=postgres`. Always run a runtime image and its migration image with the same tag.

### Multi-participant control plane

A single control plane can serve several participant contexts. For 1.0.0 this model has been completed and hardened:

- assets, contract definitions and policy definitions are identified by `(participantContextId, id)`, so ids only need
  to be unique within a participant context
  ([decision record](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-09-22-per-participant-resource-ids));
- every access to a resource is checked against the participant context, and deactivated participant contexts are
  rejected on the management API and on DSP;
- a participant context can only be deleted once it holds no data
  ([decision record](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-12-02-participant-context-deletion));
- participant context configuration supports JSON merge patch and is validated.

### Robust state machines

- Contract negotiations and transfer processes now carry an optimistic-locking **version** in addition to their lease.
  A stale write is rejected with `409 Conflict` instead of overwriting newer state
  ([decision record](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-10-14-stateful-entity-versioning)).
- Leases are stored on the entity itself, and their duration can be configured
  (`edc.negotiation.state-machine.lease-duration`, `edc.transfer.state-machine.lease-duration`,
  `edc.policy.monitor.lease-duration`).
- The task-based state machine processes NATS messages with a pool of workers
  (`edc.nats.{cn,tp}.subscriber.workers`). Failed tasks are retried with a backoff.
- Outgoing DSP messages are retried with a configurable backoff (`edc.negotiation.send.retry.*`,
  `edc.transfer.send.retry.*`).

### Jackson 3

All three repositories now use **Jackson 3.x**. The default and JSON-LD object mappers have been merged. Custom
extensions that use Jackson directly have to move to the Jackson 3 packages (`tools.jackson.*`). The annotations stay
in `com.fasterxml.jackson.annotation`.

---

## New features

### Connector

- **Data Plane Signaling**: support for DPS 1.0 (verified against the DPS TCK). This includes the OAuth2 token exchange
  authorization profile (`edc.dps.oauth2.tokenexchange.*`), asynchronous data planes, retries of transient signaling
  failures, and data plane client secrets stored in the vault.
- **Dataspace profiles**: a management vertical for `DataspaceProfile` objects with trusted issuers, which can also be
  set through configuration. Policy definitions are validated against the active profile.
- **Partners and partner groups** management APIs
  ([decision record](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-09-22-partners-and-partner-groups)).
- **Manual approval of contract negotiations**: a provider negotiation is held when its contract policy does not pass
  the `approval.contract.negotiation` scope, and it can be approved or rejected through the Management API. The
  approval context includes the asset, the contract definition and the counter-party claims
  ([decision record](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-10-07-contract-negotiation-approval)).
- **Retiring contract agreements**, with un-retire support and events.
- **DCP scope management** API and SQL store, and a request scope extractor registry for custom scope extraction
  ([decision record](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-10-19-request-scope-extractor)).
- **CEL policies**: CEL expressions can be loaded from configuration (`edc.policy.cel.expressions`). The strings,
  bindings and sets extension libraries are enabled, verifiable credential helpers are added, and evaluation results
  are cached.
- **JSON-LD document cache** vertical and dynamic JSON schema validation (`/v5/cacheddocuments`,
  `/v5/schemavalidators`).
- **Catalog**: an optional maximum DSP catalog page size (`edc.dsp.catalog.limit.max`), pagination through a provider
  catalog via its pagination links, and a multi-participant catalog cache. The federated catalog crawler has been
  simplified and can be bounded (`edc.catalog.cache.crawl.*`).
- **Security Token Service** backed by a signing service, plus an STS registry for services.
- **NATS**: NKey authentication, and the ack wait is kept while a message is being processed.
- **Observability**: an observability feature BOM, and configurable Jersey metrics contexts (`edc.metrics.jersey.contexts`).
- **Management API**: OAuth2 audience validation when configured (`edc.iam.oauth2.audience`), and a warning at startup
  when no authentication is configured.
- **HTTP client**: configurable OkHttp dispatcher limits (`edc.http.client.max.requests[.per.host]`).
- **Java 25** compilation support.

### IdentityHub and IssuerService

- **Identity API `v1`** is stable (previously `v1beta`).
- **Several DCP profiles per issuer**: each credential definition has a DCP profile, which determines the credential
  format and the status list type. `edc.issuer.dcp.profile` is now a comma-separated list. A new Admin API endpoint
  lists the available DCP profiles.
- **Issuer Admin API `v2alpha`**, with a `PATCH` endpoint for holder properties.
- **Dynamic scope mapping**: scopes can be resolved at runtime.
- **Asynchronous credential requests and deliveries**, with bounded retries and status polling
  (`edc.iam.credential.request.*`).
- **Status lists** follow the VC Data Model 2.0, are renewed before they expire, and are available for every status list
  type (`edc.issuer.statuslist.*`).
- `privateProperties` on attestation and credential definitions.
- Superseded credentials are deactivated on the holder side.
- Participant contexts can be created without key pairs, which can be added later, for example when they are generated
  out of band. Flags allow skipping API key and STS account provisioning.
- The DID `capabilityInvocation` relationship is set, and keys are only published under the relationships of their
  usages.
- Lease embedding and versioning for stateful entities, as in the Connector.
- All-in-one BOMs and Docker images for IdentityHub and IssuerService.

### Security hardening

Many changes in this release tighten the verification of tokens, credentials and presentations. Notable examples:

- credentials and presentations are bound to their issuer's or holder's key, and the verification relationship of the
  signing key is checked;
- `jti` and `iat` are required in self-issued ID tokens, replay protection is on by default, and JTI entries expire
  with their tokens;
- audience and lifetime of VCDM 2.0 and Linked Data presentations are checked;
- Linked Data Proof credential support is now **opt-in**;
- issuer trust is checked before any rule that fetches remote resources, and trusted issuers must support all types of
  a credential;
- DID resolution and presentation queries have bounded HTTP calls, timeouts and response sizes;
- DSP error codes are aligned with the DSP HTTPS bindings. Transient conditions are answered with `503`, so the
  counter-party retries;
- the Issuer endpoints can be restricted to public HTTPS hosts, and the request body size of the DCP endpoints is
  limited.

Some of these changes make the runtime stricter. Credentials, presentations or tokens that were accepted by 0.18 may be
rejected by 1.0.0 if they do not conform to the specifications.

---

## Removals

| Removed                                                         | Replacement / notes                                                                                     |
|-----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Management API `v3`                                             | Use `v4` (single participant) or `v5` (multi-participant)                                               |
| Data plane framework, `data-plane-spi`, Kafka data plane, provisioning | Use the [Data Plane SDKs](https://github.com/eclipse-dataplane-core) and Data Plane Signaling. See the [data plane migration]({{< ref "/blog/20260519-data-plane-migration" >}}) post |
| EDR store, EDR classes and settings (`edc.edr.*`)               | None. With Data Plane Signaling, the data plane provides the access information                        |
| Schema Bootstrapper (`sql-bootstrapper`, `edc.sql.schema.autocreate`) and the per-module schema files | Migration scripts and migration images                                                          |
| Atomikos transaction extension (`edc.atomikos.*`)               | None. See the [decision record](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-09-24-remove-atomikos) |
| `responseChannel` feature                                       | None                                                                                                    |
| `extensibleProperties` on `Policy`                              | None                                                                                                    |
| `RemoteMessage`                                                 | Inlined into `ProtocolRemoteMessage`                                                                    |
| Namespaced ids (internal usage)                                 | Plain ids, scoped by participant context                                                               |
| `DataAddressValidator`                                          | None                                                                                                    |
| Fine-grained SPI and lib modules                                | Consolidated modules, see above                                                                         |
| `boot`, `runtime-spi`, `junit-base` in the Connector repository | Same modules, now built in Runtime-Metamodel                                                            |
| APIs deprecated in 0.15.0, 0.16.0 and 0.17.0                    | See the deprecation notes of those releases                                                             |

### Renamed settings and APIs

| Before                                 | After                                                        |
|----------------------------------------|--------------------------------------------------------------|
| `web.http.protocol.virtual`            | `edc.dsp.callback.virtual`                                   |
| `Operator.IN`                          | `Operator.IS_PART_OF` (`IN` is deprecated)                   |
| `transferTypes` (data plane instances) | `profiles`                                                   |
| Identity API `/v1beta`                 | `/v1`                                                        |
| Credential definition `format`         | Credential definition DCP `profile`                          |

---

## Migration guide

This is an overview of the steps that apply to most adopters coming from 0.18.x. The release notes of each repository
list every change in detail.

### 1. Update the build

1. Bump all `org.eclipse.edc` dependencies to `1.0.0`.
2. Replace dependencies on individual SPI and lib modules with the consolidated ones: `core-spi`, `control-plane-spi`,
   `decentralized-claims-spi`, `core-lib`, `control-plane-lib`, `jsonld-lib` and `dsp-lib`. Package names have not
   changed, so in most cases only the build files need updating.
3. Remove dependencies on data plane modules, `data-plane-spi`, the Kafka data plane, `sql-bootstrapper`, the
   Atomikos extension and the Management API `v3` modules.
4. If you build your own extensions, migrate Jackson core and databind imports to Jackson 3 (`tools.jackson.*`), and replace
   `Operator.IN` with `Operator.IS_PART_OF`.
5. Consider whether the new BOMs, including the all-in-one BOMs, or the official Docker images can replace your own
   distribution.

### 2. Select features in the configuration

Having a module on the classpath is no longer enough for feature-bound extensions. **Without the following settings,
the runtime falls back to in-memory stores, the in-memory vault and the polling state machine:**

```properties
edc.feature.persistence=postgres      # if you use the SQL stores
edc.feature.vault=hashicorp           # if you use the HashiCorp Vault
edc.feature.statemachine=task         # if you use the NATS-based task state machine
edc.feature.events=nats               # if you publish events to NATS
edc.feature.observability=true        # if you use the Micrometer metrics
edc.feature.keypairs=transit          # IdentityHub: if you use HashiCorp Vault Transit key pairs
```

At startup, the runtime logs the value of every feature key and the extensions that were not loaded because of it.
Check this log after the upgrade.

### 3. Migrate the database

EDC did not guarantee a stable schema before 1.0, and **there are no migrations from pre-1.0 schemas**. The
recommended approach is to **start with an empty database** and let the migration image create the schema:

- run `ghcr.io/eclipse-edc/<component>-migrations:1.0.0` before the runtime starts, for example as a Kubernetes init
  container or Job. A non-zero exit code means that the migration failed and the runtime must not be started;
- use a separate schema per component (recommended), or a separate Flyway history table per component if they share a
  schema;
- remove `edc.sql.schema.autocreate` from your configuration.

If you have to keep existing data, bring your schema to the state of `V1.0.0__init.sql` yourself and mark it as
migrated with Flyway's `baseline` command. Note that, among other changes, assets, contract definitions and policy
definitions now have composite primary keys on `(participant_context_id, id)`, and IssuerService credential definitions
have a `profile` column instead of `format`.

### 4. Update API clients

- Move Management API clients from `v3` to `v4` or `v5`. See
  [Management API upcoming versions]({{< ref "/blog/20260217-management-api-upcoming-versions" >}}).
- Move Identity API clients from `/v1beta` to `/v1`.
- Give IssuerService credential definitions a DCP `profile` instead of a `format`.
- A `QuerySpec` built in code without a limit is now unlimited; it used to be capped at 50. Use `QuerySpec.firstPage()`
  or `QuerySpec.Builder.defaultPageSize()` where you want a page of the default size. API requests without a limit are 
  not affected and still return 50 results.
- Expect `409 Conflict` on concurrent updates of negotiations and transfer processes, and `503` for transient DSP
  conditions. Clients should retry in both cases.

### 5. Update the data plane integration

Data planes have to implement Data Plane Signaling. Register them with an authorization profile. Follow the
[data plane migration guide]({{< ref "/blog/20260519-data-plane-migration" >}}).

### 6. Review renamed and removed settings

- `web.http.protocol.virtual` → `edc.dsp.callback.virtual`
- remove `edc.sql.schema.autocreate`, `edc.atomikos.*`, `edc.edr.*` and data plane settings
  (`edc.dataplane.*`, `edc.dpf.selector.url`, `web.http.provision.*`)
- review the new settings for leases, retries, NATS workers and HTTP client limits. Their defaults are suitable for most
  deployments.

---

## Thank you

EDC 1.0.0 is the result of the work of many contributors and adopters who tested the release candidates and reported
issues. Thank you all!

Artifacts are available on Maven Central under the `org.eclipse.edc` group, and images on
[GHCR](https://github.com/orgs/eclipse-edc/packages). Questions and feedback are welcome on the
[EDC GitHub organisation](https://github.com/eclipse-edc).
