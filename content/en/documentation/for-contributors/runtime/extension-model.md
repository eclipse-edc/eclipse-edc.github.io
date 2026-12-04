---
title: Extension Model
weight: 30
---

<!-- TOC -->
* [1. Extension basics](#1-extension-basics)
* [2. Autodoc and Metamodel Annotations](#2-autodoc-and-metamodel-annotations)
* [3. Configuration and best practices](#3-configuration-and-best-practices)
* [4. Binding an extension to a feature](#4-binding-an-extension-to-a-feature)
<!-- TOC -->

## 1. Extension basics

Three things are needed to register an extension module with the EDC runtime:

1. a class that implements `ServiceExtension`
2. a [provider-configuration file](https://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html)
3. adding the module to your runtime's build file. EDC uses Gradle, so your runtime build file should contain

```groovy
runtimeOnly(project(":module:path:of:your:extension"))
```

Extensions should **not** contain business logic or application code. Their main job is to

- read and handle [configuration](./extension-model.md#3-configuration-and-best-practices)
- instantiate and register services with the service context (read more [here](./dependency-injection.md))
- allocate and free resources, for example scheduled tasks

## 2. Autodoc and Metamodel Annotations

EDC can automatically generate documentation about its extensions, about the settings used therein and about its
extension points. This feature is available as Gradle task:

```bash
./gardlew autodoc
```

Upon execution, this task generates a JSON file located at `build/edc.json`, which contains structural information about
the extension, for example:

<details>
  <summary>Autodoc output in edc.json</summary>

```json
[
  {
    "categories": [],
    "extensions": [
      {
        "categories": [],
        "provides": [
          {
            "service": "org.eclipse.edc.web.spi.WebService"
          },
          {
            "service": "org.eclipse.edc.web.spi.validation.InterceptorFunctionRegistry"
          }
        ],
        "references": [
          {
            "service": "org.eclipse.edc.web.spi.WebServer",
            "required": true
          },
          {
            "service": "org.eclipse.edc.spi.types.TypeManager",
            "required": true
          }
        ],
        "configuration": [
          {
            "key": "edc.web.rest.cors.methods",
            "required": false,
            "type": "string",
            "description": "",
            "defaultValue": "",
            "deprecated": false
          }
          // other settings
        ],
        "name": "JerseyExtension",
        "type": "extension",
        "overview": null,
        "className": "org.eclipse.edc.web.jersey.JerseyExtension"
      }
    ],
    "extensionPoints": [],
    "modulePath": "org.eclipse.edc:jersey-core",
    "version": "0.8.2-SNAPSHOT",
    "name": null
  }
]
```

</details>

To achieve this, the [EDC Runtime Metamodel](https://github.com/eclipse-edc/Runtime-Metamodel) defines several
annotations. These are not required for compilation, but they should be added to the appropriate classes and fields with
proper attributes to enable good documentation. For detailed information please read [this chapter](../developer-tools.md#3-autodoc).

Note that `@Provider`, `@Inject`, `@Provides` and `@Requires` are used by Autodoc to resolve the dependency graph for
documentation, but they are also used by the runtime to resolve service dependencies. Read more about that
[here](./dependency-injection.md).

## 3. Configuration and best practices

One important task of extensions is to read and handle configuration. For this, the `ServiceExtensionContext` interface
provides the `getConfig()` group of methods.

Configuration values can be _optional_, i.e. they have a default value, or they can be _mandatory_, i.e. no default
value. Attempting to resolve a mandatory configuration value that was not specified will raise an `EdcException`.

EDC's configuration API can resolve configuration from three places, in this order:

1. from a `ConfigurationExtension`: this is a special extension class that provides a `Config` object. EDC ships with a
   file-system based config extension.
2. from environment variables: `edc.someconfig.someval` would map to `EDC_SOMECONFIG_SOMEVAL`
3. from Java `Properties`: can be passed in through CLI arguments, e.g. `-Dedc.someconfig.someval=...`

Best practices when handling configuration:

- resolve early, fail fast: configuration values should be resolved and validated as early as possible in the
  extension's `initialize()` method.
- don't pass the context: it is a code smell if the `ServiceExtensionContext` is passed into a service to resolve config
- annotate: every setting should have a `@Setting` annotation
- no magic defaults: default values should be declared as constants in the extension class and documented in the
  `@Setting` annotation.
- no secrets: configuration is the wrong place to store secrets
- naming convention: every config value should start with `edc.`

## 4. Binding an extension to a feature

An extension on the classpath is loaded by default. An extension can instead be bound to a _feature_, a capability of
the runtime for which several implementations may be on the classpath, e.g. the persistence or the vault. Then it is
only loaded if the runtime configuration selects it. This way, a distribution can contain all major features and
leave the choice to configuration.

A feature is represented by a configuration key, the _feature key_. By convention, all feature keys start with
`edc.feature.`. An extension is bound to a feature with the `featureKey` and `featureValue` attributes of `@Extension`:

```java
@Extension(value = "SQL asset index", featureKey = "edc.feature.persistence", featureValue = "postgres")
public class SqlAssetIndexServiceExtension implements ServiceExtension {
    // ...
}
```

The rules are:

- an extension that is not bound to a feature is always loaded;
- an extension that is bound to a feature is loaded if the feature key is configured with exactly its `featureValue`;
- if the feature key is not configured, the extension is loaded only if it declares `loadAsDefault = true`. This is how
  the default implementation of a feature is expressed;
- if a feature key is configured with a value that no extension on the classpath declares, the runtime fails to start,
  listing the known values. This catches misspelled values, which would otherwise silently select the default. To turn
  off a feature, leave its key out instead of setting it to `false`;
- an extension is bound to at most one feature.

The feature keys are evaluated once at boot time, against the runtime configuration (configuration extensions,
environment variables and system properties). Values stored in the vault or in the configuration of a participant
context are not considered. The selected value of every feature key, and the extensions skipped because of it, are
logged at `DEBUG` level.

An extension that is not loaded is removed before the dependency graph is built, so it behaves as if it were not on the
classpath:

- it is not injected and receives no lifecycle callback (`initialize`, `prepare`, `start`, `shutdown`, `cleanup`);
- it registers no service, neither through `@Provider` methods nor through `@Provides`;
- its `@Setting` and `@Configuration` fields are not evaluated, so missing configuration of a feature that is not
  loaded is not an error.

Services it would have provided are resolved from the remaining extensions or from a
[default provider](./dependency-injection.md#6-advanced-concepts-default-providers). If neither exists, the runtime reports an unsatisfied dependency.
An extension that is loaded validates its configuration as usual: there is no fallback to another implementation if
the selected feature is misconfigured or its infrastructure is not reachable.

Extension classes are still discovered and instantiated by the `ServiceLoader`, before the features are evaluated, so
their constructors and static initializers must be free of side effects.

Autodoc records the binding of an extension in `edc.json` (`featureKey`, `featureValue`, `loadAsDefault`).

Feature bindings also apply to test runtimes: a test that is meant to run against e.g. PostgreSQL must configure
`edc.feature.persistence=postgres`, otherwise it runs against the in-memory stores and may still pass.

The features of the Connector are listed in
[Distributions, Deployment, and Operations](../../for-adopters/distributions-deployment-operations/_index.md#selecting-features-through-configuration).
