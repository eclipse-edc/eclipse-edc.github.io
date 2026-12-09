---
title: Distributions, Deployment, and Operations
description: Explains how to create distributions and design deployment architectures. This chapter also provides an overview of *Management Domains* and system configuration.
weight: 70
---

## Using Bills-of-Material (BOMs)

In the Maven/Gradle world, _bills-of-material_ are meta-modules with the sole purpose of declaring dependencies onto other modules. This greatly reduces the number of dependencies a developer needs to declare. By simply referencing the BOM module, all transitive dependencies are also referenced. The Eclipse Dataspace Components project [declares several BOMs](https://search.maven.org/search?q=g:org.eclipse.edc%20AND%20bom). The most important ones are listed here:

- `controlplane-base-bom`: base BOM for a single participant ("classic") EDC control plane without an `IdentityService` implementation. Attempting to run this directly will result in an exception
- `controlplane-dcp-bom`: controlplane that uses [DCP](https://github.com/eclipse-dataspace-dcp/decentralized-claims-protocol) as identity system
- `controlplane-virtual-base-bom`: base BOM for a multi-participant ("virtual") control plane, with the v5 Management API, [participant contexts](../control-plane/participant-contexts/_index.md), dataspace profiles, CEL and partners, and task-based state machines
- `controlplane-virtual-poll-base-bom`: the same, with the poll-based state machines instead of the task-based ones
- `controlplane-virtual-feature-sql-bom`, `controlplane-virtual-feature-dcp-bom`, `controlplane-virtual-feature-nats-bom`: SQL persistence, DCP, and the NATS publishers and subscribers of the task-based state machines for the multi-participant control plane
- `controlplane-all-in-one`: the multi-participant control plane with all major features on the classpath: both state machines, SQL persistence, the HashiCorp Vault, NATS event publishing and NKey authentication, and observability. Which of them are loaded is [selected through configuration](#selecting-features-through-configuration)

The single participant and the multi-participant BOMs can't be combined in one runtime.

**Credential formats in the DCP BOMs:** the DCP BOMs verify JWT-based presentations and credentials only (VCDM 1.1 JWT and VCDM 2.0 JOSE). Linked-Data proof (LDP) credentials are not a first-class citizen in EDC and are not supported out of the box: a runtime that has to accept LDP presentations must add the `org.eclipse.edc:decentralized-claims-ldp` extension explicitly. Without it, LDP presentations are rejected. The LDP support is provided as is: adopters who enable it are responsible for assessing and hardening it for their deployment.

**Self-issued ID tokens in the DCP BOMs:** as required by the [DCP specification](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/#self-issued-id-tokens), tokens without a `jti` or an `iat` claim are rejected, and a token is accepted only once (`edc.iam.accesstoken.jti.validation`, default `true`). The EDC and IdentityHub STS set both claims. To accept tokens from counter-parties whose token issuer doesn't, set `edc.iam.accesstoken.claims.required=false`.

**FederatedCatalog:**

- `federatedcatalog-base-bom`: base BOM for FC modules. Does not contain any `IdentityService` implementation
- `federatedcatalog-dcp-bom`: adds DCP to the FederatedCatalog base BOM

**IdentityHub:**

- `identityhub-base-bom`: base BOM for IdentityHub. No DCP modules included
- `identityhub-bom`: default IdentityHub runtime including DCP and the embedded SecureTokenService (STS)
- `identityhub-oauth2-bom`: IdentityHub whose Identity API is secured with OAuth2 tokens instead of API keys
- `issuerservice-base-bom`, `issuerservice-bom`, `issuerservice-oauth2-bom`: the same for the IssuerService

In addition, most components also provide a `*-feature-sql-bom` BOM, which simply adds SQL persistence for all related entities, for example Assets, ContractDefinitions, etc. in the control plane BOM.

## Selecting features through configuration

Putting a module on the classpath is not always enough to use it. Some extensions are bound to a _feature_ (see
[Extension Model](../../for-contributors/runtime/extension-model.md#4-binding-an-extension-to-a-feature)) and are only
loaded if the runtime configuration selects them, with an `edc.feature.*` key. This is how one distribution, such as
`controlplane-all-in-one`, can contain several implementations of a feature and leave the choice to configuration.

| Feature key | Value | Loads | Without the key |
|---|---|---|---|
| `edc.feature.persistence` | `postgres` | the SQL stores, and the SQL core, schema bootstrapper, lease and connection pool extensions | in-memory stores |
| `edc.feature.vault` | `hashicorp` | the HashiCorp Vault extensions (`vault-hashicorp`) | in-memory vault |
| `edc.feature.statemachine` | `polling` | the poll-based state machines (`TransferManagerExtension`, `ContractManagerExtension`) | loaded by default |
| `edc.feature.statemachine` | `task` | the [task-based state machines](../control-plane/task-based-state-machines/_index.md): task core, task executors, NATS task publishers and subscribers | not loaded |
| `edc.feature.events` | `nats` | [NATS event publishing](../observability/_index.md#5-publishing-events-to-nats) (`events-nats`) | no events published to NATS |
| `edc.feature.nats.auth` | `nkey` | NKey authentication of all NATS connections (`nats-auth-nkey`) | NATS connections without credentials |
| `edc.feature.observability` | `true` | the Micrometer extensions: core, Jetty and Jersey metrics | no metrics recorded |

The keys are read from the runtime configuration (configuration file, environment variables, e.g.
`EDC_FEATURE_PERSISTENCE=postgres`, or system properties), never from the vault or from the configuration of a
participant context. Keep in mind that:

- **the keys are required whenever the modules are present**, not only in the all-in-one distribution. A runtime that
  contains the SQL modules but doesn't set `edc.feature.persistence=postgres` starts with the in-memory stores
  _without reporting an error_; the same holds for the HashiCorp Vault and `edc.feature.vault=hashicorp`. Runtimes
  that were built before feature bindings existed must add these keys when they upgrade.
- **a value that no extension on the classpath declares fails the startup**, e.g. a misspelled value, or
  `edc.feature.statemachine=polling` on a runtime that only contains the task-based state machines. To turn a feature
  off, leave its key out: `edc.feature.observability=false` is not a valid value.
- **a selected feature is not optional**: if its configuration is missing or its infrastructure is unreachable, the
  runtime fails to start, it doesn't fall back to another implementation. For example, `edc.feature.nats.auth=nkey`
  requires `edc.nats.auth.nkey.seed.path`.
- `edc.feature.statemachine` defaults to `polling`. A runtime that only contains the task-based state machines, such as
  one built from `controlplane-virtual-base-bom`, must set `edc.feature.statemachine=task`: without it, the runtime
  starts, but no negotiation or transfer process progresses.
- with `edc.feature.persistence=postgres` and the poll-based state machines, the SQL task store is loaded but unused.
- the OpenTelemetry monitor (`otel-monitor`) is not bound to a feature: it emits nothing unless an OpenTelemetry SDK or
  the OpenTelemetry Java agent is present.

To check which extensions were skipped, enable `DEBUG` logging: the runtime logs the value of every feature key and the
extensions it did not load because of it.

## Using the Basic Template Repository to Create Distributions

The [Modules, Runtimes, and Components](../modules-runtimes-components/_index.md) chapter explained how EDC is built on a module system. Runtimes are assembled to create a _component_ such as a control plane, a data plane, or an identity hub. EDC itself does not ship runtime distributions since it is the job of downstream projects to bundle features and capabilities that address the specific requirements of a dataspace or organization. However, EDC provides the [Basic Template Repository](https://github.com/eclipse-edc/Template-Basic) to facilitate creating extensions and runtime distributions.

The EDC Basic Template Repository can be forked and used as a starting point for building an EDC distribution. You will need to be familiar with Maven Repositories and [Gradle](https://gradle.org/). Once the repository is forked, custom extensions can be added and included in a runtime. The template is configured to create runtime Docker images, which are designed to be deployed as separate processes, such as Kubernetes `Replicasets`. EDC doesn't provide a data plane: data planes are separate applications that implement the [Data Plane Signaling](https://eclipse-dataplane-signaling.github.io/dataplane-signaling) protocol (see [Data Plane](../data-plane/_index.md)).

> EDC distributions can be created using other build systems if they support Maven dependencies since EDC modules are released to Maven Central. Using Gradle as the build system for your distribution has several advantages. One is that the distribution project can incorporate [EDC Gradle Plugins](https://github.com/eclipse-edc/GradlePlugins) such as the Autodoc and Build plugins to automate and remove boilerplate tasks.

Note: the template repository also leverages the BOM system.

## Deployment Architectures and Operations

EDC does not dictate a specific deployment architecture. Components may be deployed to an edge device as a single low-footprint runtime or across multiple high-availability clusters. When deciding on an appropriate deployment architecture and operations setup, three considerations should be taken into account:

- How is your organization structured to manage data sharing?
- How should scaling be done?
- What components need to be highly available?

The answers to these questions will help define the required deployment architecture. We recommend starting with the simplest solution possible and only adding complexity when required. For example, a data plane must often be highly available and scalable, but a control plane does not. In this case, the deployment architecture should split the components and allocate different cluster resources to the data plane. We will now examine each question and how they impact deployment architectures.

## Management Domains

The first question that needs to be assessed is: How is your organization structured to manage data sharing? In the simplest scenario, an organization may have a single IT department responsible for data sharing and dataspace membership company-wide. This is relatively easy to solve. EDC components can be deployed and managed by the same operations team. The deployment architecture will be influenced more by scaling and high-availability requirements.

Now, let's look at a more complex case in which a multinational organization delegates data-sharing responsibilities to individual units. Each unit has its own IT department and data centers. In this setup, EDC components must be deployed and managed separately. This will impact control planes, data planes, and Identity Hubs. For example, the company could operate a central Identity Hub to manage organizational credentials and delegate control plane and data plane operations to the units. This requires a more complex deployment architecture where control and data planes may be hosted in separate environments, such as multiple cloud tenants.

To accommodate diverse deployment requirements, EDC supports _management domains._ A management domain is **_a realm of control over a set of EDC components_**. Management domains enable the operational responsibility of EDC components to be delegated throughout an organization. The following components may be included in a single management domain or spread across multiple domains:

- Catalog Server
- Control Plane
- Data Plane
- Identity Hub

To simplify things, we will focus on how a catalog server, control plane, and data plane can be deployed before discussing the Identity Hub. Management domains may be constructed to support the following deployment topologies.

### Type 1: Single Management Domain

A single management domain deploys EDC components under one unified operations setup. In this topology, EDC components
can be deployed to a single, collocated process (management domains are represented by the black bounding box):

![](single-instance.svg)

**_Type 1: One management domain controlling a single instance_**

More complex operational environments may deploy EDC components as separate clustered instances under the operational
control of a single management domain. For example, a Kubernetes cluster could be deployed with separate _ReplicateSets_
running pods of catalog servers, control planes, and data planes:

![](cluster.svg)

**_Type 1: One management domain controlling a cluster of individual ReplicaSets_**

### Type 2: Distributed Management Domains

Single management domain topologies are not practical in organizations with independent subdivisions. Often, each subdivision is responsible for all or part of the data-sharing process. To accommodate these use cases, EDC components deployed to separate operational contexts (and hence separate management domains) must function together.

Consider the example of a large multinational conglomerate, Foo Industries, which supplies parts for widget production. Foo Industries has separate geographic divisions for production. Each division is responsible for sharing its supply chain data with Foo's partners as part of the Widget-X Dataspace. Foo Industries participates under a single corporate identity in the dataspace, in this case using the Web DID `did:web:widget-x.foo.com`. Some partners may have access to only one of Foo's divisions.

Foo Industries can support this scenario by adopting a **_distributed management domain topology_**. There are several different ways to distribute management domains.

#### Type 2A: DSP Catalog Referencing EDC Stacks

Let's take the simplest to start: each division deploys an EDC component stack. Externally, Foo Industries presents a unified DSP Catalog obtained by resolving the catalog endpoint from Foo's Web DID, `did:web:widget-x.foo.com`. The returned catalog will contain entries for the Foo Industries divisions a client can access (the mechanics of how this is done are explained below). Specifically, the component serving the DSP catalog would _not_ be an EDC component, and thus not be subject to any management domains. To support this setup, Foo Industries could deploy the following management domains:

![](distributed-type2a.svg)

**_Type 2A: Distributed Management Domains containing an EDC stack_**

Here, two primary management domains contain a full EDC stack each. A root catalog (explained below) serves as the main entry point for client requests.

#### Type 2B: EDC Catalog Server and Control/Data Plane Runtimes

Foo Industries could also choose to deploy EDC components in separate management domains. For example, a central catalog server that runs in its own management domain and that fronts two other management domains consisting of control/data plane runtimes:

![](distributed-type2b.svg)

**_Type 2B: Distributed Management Domains containing a Catalog Server and separate Control/Data Plane runtimes_**

#### Type 2C: Catalog Server/Control Plane with Data Plane Runtime

Or, Foo Industries could elect to run a centralized catalog server/control plane:

![](distributed-type2c.svg)

**_Type 2C: Distributed Management Domains containing a Catalog Server/Control Plane and separate Data Plane runtimes_**

### Identity Hub

The primary deployment scenario for Identity Hub is to run it as a central component under its own management domain. While Identity Hub instances could be distributed and included in the same management domains as a control/data plane pair, this would entail a much more complex setup, including credential, key, and DID document replication that is not supported out-of-the-box.

### Setting Up Management Domains

Management domains are straightforward to configure as they mainly involve catalog setup. Recall how catalogs are structured as described in the chapter on [Control Plane concepts](Control Plane Concepts.md). Catalogs contain _datasets_, _distributions_, and _data services_. Distributions define the wire protocol used to transfer data and refer to a data service endpoint where a contract agreement can be negotiated to access the data. What was not mentioned is that a catalog is a dataset, which means catalogs can contain sub-catalogs. EDC takes advantage of this to implement management domains using linked catalogs. Here's an example of a catalog with a linked sub-catalog:

```json
{
  "@context": [
    "https://w3id.org/dspace/2025/1/context.jsonld"
  ],
  "@id": "urn:uuid:3afeadd8-ed2d-569e-d634-8394a8836d57",
  "@type": "Catalog",
  "title": "Foo Industries Provider Root Catalog",
  "description": ["A catalog of catalogs"],
  "catalog": {
    "@type": "Catalog",
    "description": ["Foo Industries Sub-Catalog"],
    "distribution": {
      "@type": "Distribution",
      "accessService": "urn:uuid:4aa2dcc8-4d2d-569e-d634-8394a8834d77"
    },
    "service": [
      {
        "@id": "urn:uuid:4aa2dcc8-4d2d-569e-d634-8394a8834d77",
        "@type": "DataService",
        "endpointURL": "https://foo-industries.com/subcatalog"
      }
    ]
  }
}
```

In this case, the data service entry contains an `endpointURL` that resolves the contents of the sub-catalog. EDC deployments can consist of multiple sub-catalogs and nested sub-catalogs to reflect a desired management structure. For example, Foo Industries could include a sub-catalog for each division in its root catalog, where sub-catalogs are served from separate management domains. This setup would correspond to Type 2A shown above.

#### Configuring Linked Catalogs

Datasets are created from assets. The same is true for linked catalogs. Adding the following asset with the root catalog server's Management API is the first step to creating a sub-catalog entry:

```json
{
  "@context": [
    "https://w3id.org/edc/connector/management/v2"
  ],
  "@id": "subcatalog-id",
  "@type": "CatalogAsset",
  "properties": {
    "http://www.w3.org/ns/dcat#endpointURL": "https://foo-industries.com/subcatalog"
  }
}
```

There are two things to note. First, the `@type` is set to CatalogAsset (which Json-Ld expands to `https://w3id.org/edc/v0.0.1/ns/CatalogAsset`). Second, the `dcat:endpointURL` property is set to the sub-catalog's **_publicly accessible_** URL. (Older versions read it from the `baseUrl` of the asset's `dataAddress`, which still works but is deprecated.)

The next step in creating a sub-catalog is to decide on access control, that is, which clients can see the sub-catalog. Recall that this is done with a contract definition. A contract definition can have an empty policy ("allow all") or require specific credentials. It can also apply to (select) all sub-catalogs, sub-catalogs containing a specified property value, or a specific sub-catalog. The following contract definition applies an access policy and selects the previous sub-catalog:

```json
{
  "@context": [
    "https://w3id.org/edc/connector/management/v2"
  ],
  "@type": "ContractDefinition",
  "@id": "test-id",
  "accessPolicyId": "access-policy-1234",
  "contractPolicyId": "contract-policy-5678",
  "assetsSelector": [
    {
      "@type": "Criterion",
      "operandLeft": "id",
      "operator": "in",
      "operandRight": ["subcatalog-id"]
    }
  ]
}
```

Alternatively, the following contract definition example selects a group of sub-catalogs in the "EU" region:

```json
{
  "@context": [
    "https://w3id.org/edc/connector/management/v2"
  ],
  "@type": "ContractDefinition",
  "@id": "test-id",
  "accessPolicyId": "group-access-policy-1234",
  "contractPolicyId": "contract-policy-5678",
  "assetsSelector": [
    {
      "@type": "Criterion",
      "operandLeft": "region",
      "operator": "=",
      "operandRight": "EU"
    }
  ]
}
```

Once the catalog asset and a corresponding contract definition are loaded, a sub-catalog will be included in a catalog response for matching clients. Clients can then resolve the sub-catalogs by following the appropriate data service link.

#### Management Domain Considerations

If connector components are deployed to more than one management domain, it's important to keep in mind that contract agreements, negotiations, and transfer processes will be isolated to a particular domain. In most cases, that is the desired behavior. If you need to track contract agreements across management domains, one way to do this is to build an EDC extension that replicates this information to a central store that can be queried. EDC's eventing system can be used to implement a listener that receives contract and transfer process events and forwards the information to a target destination.

### Component Scaling

Management domains help align a deployment architecture with an organization's governance requirements for data sharing. Another factor that impacts deployment architecture is potential scalability bottlenecks. While measurements are always better than assumptions, the most likely potential bottleneck is moving data from a provider to a consumer, in other words, the data plane.

Two design considerations are important here. First, as explained in the chapter on [Control Plane concepts](Control Plane Concepts.md), do not model assets in a granular fashion. For example, if data consists of a series of small JSON objects, don't model those as individual assets requiring separate contract negotiations and transfer processes. Instead, model the data as a single asset that can be requested using a single contract agreement through an API.

The second consideration entails how best to optimize data plane performance. In the previous example, the data plane will likely need to be much more performant than the control plane since the request rate will be significantly greater. This means that the data plane will also need to be scaled independently. Consequently, the data plane should be deployed separately from the control plane, for example, as a Kubernetes _ReplicaSet_ running on a dedicated cluster.

### Component High Availability

Another consideration that will impact deployment architecture is availability requirements. Consider this carefully. High availability is different from reliability. High availability measures uptime, while reliability measures correctness, i.e., did the system handle an operation in the expected manner? All EDC components are designed to be reliable. For example, remote messages are de-duplicated and handled transactionally.

High availability is instead a function of an organization's requirements. A data plane must often be highly available, particularly if a shared data stream should not be subject to outages. However, a control plane may not need the same guarantees. For example, it may be acceptable for contract negotiations to be temporarily offline as long as data plane operations continue uninterrupted. It may be better to minimize costs by deploying a control plane to less robust infrastructure than a data plane. There is no hard-and-fast rule here, so you will need to decide on the approach that best addresses your organization's requirements.
