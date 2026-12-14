---
title: CEL Policy Expressions
description: Enforce policy constraints declaratively with Common Expression Language, without writing Java.
weight: 20
---

<!-- TOC -->
  * [Overview](#overview)
  * [How CEL expressions are bound](#how-cel-expressions-are-bound)
    * [Scopes](#scopes)
    * [Binding by action](#binding-by-action)
    * [Restricting by operator](#restricting-by-operator)
  * [Managing expressions with the Management API](#managing-expressions-with-the-management-api)
    * [Creating an expression](#creating-an-expression)
    * [Testing an expression](#testing-an-expression)
  * [Loading expressions from configuration](#loading-expressions-from-configuration)
  * [The evaluation context](#the-evaluation-context)
  * [Extension libraries](#extension-libraries)
  * [Verifiable Credential helper functions](#verifiable-credential-helper-functions)
    * [The credential shape](#the-credential-shape)
    * [Available functions](#available-functions)
  * [End-to-end example](#end-to-end-example)
  * [Configuration](#configuration)
  * [Partners](#partners)
  * [Extending with custom functions](#extending-with-custom-functions)
<!-- TOC -->

## Overview

The EDC [policy engine](../_index.md) takes a code-first approach: policy constraints are evaluated by Java functions
contributed as extensions. **CEL** ([Common Expression Language](https://github.com/google/cel-spec)) offers a
declarative alternative. Instead of writing, compiling, and deploying a Java function, you register a CEL
expression as a piece of data and bind it to a policy's left operand. The policy engine evaluates it through a
single dynamic constraint function, so no code needs to be shipped to add or change a rule.

This is particularly useful for credential-based access rules — "the counterparty must hold a valid membership
credential issued by X" — which would otherwise each require a dedicated policy function.

> CEL support is **experimental** and they are bundled in the edc virtual bundles (BOMs). See the
> [decision record](https://github.com/eclipse-edc/Connector/tree/main/docs/developer/decision-records/2026-01-27-adopt-cel-expressions)
> for the rationale, and the [contributor documentation](../../../../for-contributors/control-plane/entities/_index.md#27-common-expression-language-cel-policy-functions)
> for the developer-facing details and how to add your own functions.

## How CEL expressions are bound

A CEL expression is stored as a `CelExpression` with, among other fields, a **left operand** and a CEL
**expression** string. The link to a policy is the left operand: an ODRL `AtomicConstraint`'s `leftOperand`
must be **identical** to the `leftOperand` of a registered `CelExpression`. When the policy engine reaches a
constraint whose left operand matches a stored expression, it evaluates that expression instead of dispatching
to a code-based function.

Left operands are conventionally IRIs, for example
`https://w3id.org/example/credentials/MembershipCredential`. The value is opaque to the engine — it is only
used as a lookup key — but using a stable, namespaced IRI avoids collisions.

### Scopes

Policy rules are only evaluated in the [scopes](../_index.md#policy-scopes-and-bindings) they are bound to. A
`CelExpression` declares a set of `scopes`, and the engine binds the expression to exactly those policy phases:

| Scope value                     | Policy phase                                                       |
|---------------------------------|--------------------------------------------------------------------|
| `catalog`                       | catalog request                                                    |
| `contract.negotiation`          | contract negotiation                                               |
| `approval.contract.negotiation` | [contract negotiation approval](../negotiation-approval/_index.md) |
| `transfer.process`              | transfer process                                                   |
| `policy.monitor`                | policy monitor (ongoing checks)                                    |

If `scopes` is left empty it defaults to `*.` (match all scopes). Restrict the scopes to the phases where the
check is actually needed — for example, verifying a membership credential during negotiation but not again
during provisioning — to avoid redundant evaluation.

### Binding by action

In addition to the left operand, an expression may declare a set of `actions`. An expression is also bound
when the evaluated action matches one of its `actions` entries. This lets a single expression apply across
constraints that share an action rather than a single left operand.

### Restricting by operator

When several expressions share a left operand, they are combined with a logical AND: all of them must evaluate to
`true` for the constraint to be satisfied. By default, every expression is evaluated regardless of the constraint's
`operator`. An expression may declare a set of `supportedOperators` to restrict the operators it is evaluated with:

- If `supportedOperators` is empty (the default), the expression is evaluated for any operator.
- Otherwise, the expression is evaluated only when the constraint's operator is in the set; for other operators it is
  skipped.
- If none of the expressions registered for a left operand supports the constraint's operator, the constraint
  evaluates to `false` (fail closed).

Operators are given as the operator names `EQ`, `NEQ`, `GT`, `GEQ`, `LT`, `LEQ`, `IS_PART_OF`, `HAS_PART`, `IS_A`,
`IS_ALL_OF`, `IS_ANY_OF`, and `IS_NONE_OF`. The deprecated `IN` is treated as `IS_PART_OF`.

This lets you register different logic per operator for the same left operand, for example an equality check for
`EQ` and a membership check for `IS_PART_OF`:

```json
[
  {
    "@type": "CelExpression",
    "leftOperand": "https://w3id.org/example/region",
    "expression": "ctx.agent.attributes.region == this.rightOperand",
    "description": "The counterparty must be in the given region",
    "supportedOperators": ["EQ"]
  },
  {
    "@type": "CelExpression",
    "leftOperand": "https://w3id.org/example/region",
    "expression": "ctx.agent.attributes.region in this.rightOperand",
    "description": "The counterparty must be in one of the given regions",
    "supportedOperators": ["IS_PART_OF"]
  }
]
```

Policy definitions are validated against `supportedOperators` too: creating or updating a policy definition fails
if a constraint uses an operator that none of the expressions for its left operand supports.

_An expression that must **always** apply to a left operand, such as a mandatory membership check, should keep
`supportedOperators` empty. A restricted expression is skipped silently for other operators._

## Managing expressions with the Management API

CEL expressions are managed through the `cel-api-v5` extension under the `/v5beta/celexpressions` path of the
[Management API](../../_index.md#management-api). All operations require the `management-api:admin` authorization scope.

| Operation | Request                             |
|-----------|-------------------------------------|
| Create    | `POST /v5beta/celexpressions`         |
| Query     | `POST /v5beta/celexpressions/request` |
| Get by id | `GET /v5beta/celexpressions/{id}`     |
| Update    | `PUT /v5beta/celexpressions/{id}`     |
| Delete    | `DELETE /v5beta/celexpressions/{id}`  |
| Test      | `POST /v5beta/celexpressions/test`    |

The field-by-field schemas are in the
[OpenAPI reference](https://eclipse-edc.github.io/Connector/openapi/management-api/); the essentials are below.

### Creating an expression

The request body is a JSON-LD `CelExpression`. Required fields are `@context`, `@type`, `leftOperand`,
`expression`, and `description`; `@id` (a UUID is generated if omitted), `scopes`, `actions`, and
`supportedOperators` are optional.

```json
{
  "@context": [
    "https://w3id.org/edc/connector/management/v2"
  ],
  "@type": "CelExpression",
  "leftOperand": "https://w3id.org/example/credentials/MembershipCredential",
  "expression": "ctx.agent.claims.vc.valid().withType('MembershipCredential').hasClaim('status', 'active')",
  "description": "Requires a valid MembershipCredential whose subject status is active",
  "scopes": [
    "catalog",
    "contract.negotiation",
    "transfer.process"
  ]
}
```

Create returns an `IdResponse` (the `@id` and `createdAt`); `GET` and query return the full object. A sample
body is available at [celexpression.membership.json](./celexpression.membership.json).

### Testing an expression

Before binding an expression to a live policy, you can dry-run it with `POST /v5beta/celexpressions/test`. The
request carries the `expression`, the constraint triple (`leftOperand`, `operator`, `rightOperand`), and a
`params` map that stands in for the evaluation context. The response contains a boolean `evaluationResult` (or
an `error` if the expression failed to compile or evaluate):

```json
{
  "@context": [
    "https://w3id.org/edc/connector/management/v2"
  ],
  "@type": "CelExpressionTestRequest",
  "leftOperand": "https://w3id.org/example/credentials/MembershipCredential",
  "expression": "ctx.agent.id == 'did:web:consumer'",
  "operator": "EQ",
  "rightOperand": "active",
  "params": {
    "agent": {
      "id": "did:web:consumer"
    }
  }
}
```

## Loading expressions from configuration

CEL expressions are global to the runtime: they are not bound to a participant context. They can therefore also be
declared in the configuration, e.g. to ship the policy expressions of a
[dataspace profile](../../dataspace-profiles/_index.md) together with the rest of its configuration, without a seed
step through the Management API. Each expression is declared under `edc.policy.cel.expressions.<alias>.*`, where the
alias only groups the settings of one expression:

```properties
edc.policy.cel.expressions.membership.id=membership-active
edc.policy.cel.expressions.membership.left.operand=https://w3id.org/example/credentials/MembershipCredential
edc.policy.cel.expressions.membership.expression=ctx.agent.claims.vc.valid().withType('MembershipCredential').hasClaim('status', 'active')
edc.policy.cel.expressions.membership.description=Requires a valid MembershipCredential whose subject status is active
edc.policy.cel.expressions.membership.scopes=catalog,contract.negotiation,transfer.process
```

| Setting                 | Required | Description                                                                          |
|-------------------------|----------|--------------------------------------------------------------------------------------|
| `id`                    | yes      | The id of the expression                                                             |
| `left.operand`          | yes      | The left operand the expression is bound to                                          |
| `expression`            | yes      | The CEL expression                                                                   |
| `description`           | yes      | A description of the expression                                                      |
| `scopes`                | no       | Comma-separated [scopes](#scopes); all scopes if not set                             |
| `actions`               | no       | Comma-separated [actions](#binding-by-action) the expression is also bound to        |
| `supported.operators`   | no       | Comma-separated [operators](#restricting-by-operator), e.g. `EQ,IS_ANY_OF`; all if not set |

The configured expressions are loaded at start-up:

- an expression whose id does not exist yet is created, and one whose stored definition differs from the configured
  one is updated. An unchanged expression is not written again, so several replicas can start with the same
  configuration;
- expressions are validated like the ones created through the Management API: one that does not compile, or that
  declares an unknown operator, makes the start-up fail;
- expressions with other ids, e.g. created through the Management API, are left untouched. Removing an expression from
  the configuration does not delete it: delete it through the Management API;
- an expression loaded from configuration can still be changed through the Management API, but the configured
  definition is applied again at the next start-up.

## The evaluation context

Expressions are evaluated against a set of bound variables. What is available depends on the scope:

| Variable                 | Shape                                                                                               | Available in                                                                                   |
|--------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| `ctx.agent`              | `{ id, attributes, claims }` — the counterparty; `claims.vc` is the credential list                 | catalog, contract.negotiation, approval.contract.negotiation, transfer.process, policy.monitor |
| `ctx.agreement`          | `{ id, assetId, providerId, consumerId, agreementId, contractSigningDate }`                         | transfer.process, policy.monitor                                                               |
| `ctx.asset`              | `{ id, participantContextId, properties, privateProperties }` — the negotiated asset                | approval.contract.negotiation                                                                  |
| `ctx.contractDefinition` | `{ id, participantContextId, accessPolicyId, contractPolicyId, privateProperties, assetsSelector }` | approval.contract.negotiation                                                                  |
| `this`                   | `{ leftOperand, operator, odrlOperator, rightOperand }` — the ODRL constraint being evaluated       | all scopes                                                                                     |
| `now`                    | the current timestamp                                                                               | all scopes                                                                                     |

`this.rightOperand` is the value declared on the policy constraint, so an expression can compare against it
rather than hard-coding a value.

For the set-based operators `isAnyOf`, `isAllOf`, `isNoneOf` and `isPartOf` (and the deprecated `IN`),
`this.rightOperand` is always a list, also when the constraint has a single value: `"eu"` and `["eu"]` are both bound
as `['eu']`. For all other operators it is the value as declared, so a single value is a scalar and several values
are a list.

The constraint operator is available in two forms. `this.operator` holds the operator name (`EQ`, `IS_PART_OF`, …).
`this.odrlOperator` holds the ODRL term without the namespace (`eq`, `isPartOf`, …), matching what policy authors
write, and reports both `IN` and `IS_PART_OF` as `isPartOf`. A single expression can branch on it:

```
this.odrlOperator == 'eq' ? ctx.agent.attributes.region == this.rightOperand
                          : ctx.agent.attributes.region in this.rightOperand
```

Alternatively, split the logic into separate expressions with [`supportedOperators`](#restricting-by-operator).

In the `policy.monitor` and `approval.contract.negotiation` scopes there is no incoming request, so `ctx.agent` is
rebuilt from the claims stored when they were received: on the contract agreement for the policy monitor (with the
consumer as identity), and on the contract negotiation for the approval. The claims, credentials included, are not
verified again at evaluation time.

_In CEL, reading a map key that is absent aborts evaluation with an error — it does not return `false`. Guard
raw map access with the `has()` macro, or prefer the Verifiable Credential helper functions below, which are
written to return "no match" instead of erroring on missing data._

A constraint whose expression can't be evaluated denies: it is not satisfied in a permission or a duty, and it is
satisfied in a prohibition, which then applies. The evaluation error is reported as a problem of the policy context.

## Extension libraries

On top of the standard CEL functions and macros, three of the
[cel-java extension libraries](https://github.com/google/cel-java/tree/main/extensions/src/main/java/dev/cel/extensions)
are enabled. They are side-effect free and replace hand-written regexes and nested macros for generic string and list
handling.

| Library    | Adds                                                                                                                                                                       |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `strings`  | `charAt`, `format`, `indexOf`, `join`, `lastIndexOf`, `lowerAscii`, `replace`, `reverse`, `split`, `strings.quote`, `substring`, `trim`, `upperAscii`                      |
| `bindings` | the `cel.bind(name, init, expr)` macro: evaluates `init` once and makes it available as `name` in `expr`                                                                 |
| `sets`     | `sets.contains(a, b)` (`a` contains every element of `b`), `sets.intersects(a, b)` (at least one element in common), `sets.equivalent(a, b)` (same elements, in any order) |

### `strings`

A right operand given as a single comma-separated string with `eq`, e.g. `"gold, silver"`:

```
this.rightOperand.split(',').exists(l, l.trim() == ctx.agent.claims.vc.withType('MembershipCredential').claim('level'))
```

A case-insensitive comparison:

```
this.rightOperand.lowerAscii() == ctx.agent.claims.vc.withType('MembershipCredential').claim('level').lowerAscii()
```

Part of a structured identifier, e.g. the domain of a `did:web`:

```
ctx.agent.id.split(':')[2].endsWith('.example.com')
```

### `bindings`

Name an intermediate value instead of writing (and evaluating) it twice:

```
cel.bind(membership, ctx.agent.claims.vc.valid().withType('MembershipCredential'),
    membership.hasClaim('memberOf', 'Catena-X') && membership.hasClaim('status', 'active'))
```

### `sets`

The `sets` functions fit the ODRL `isAnyOf`, `isAllOf` and `isNoneOf` operators, whose right operand is always a list:

```
sets.intersects(ctx.agent.claims.vc.withType('MembershipCredential').claims('role'), this.rightOperand)
```

### All together

One expression that supports both `isAnyOf` and `isAllOf`:

```
cel.bind(roles, ctx.agent.claims.vc.valid().withType('MembershipCredential').claims('role'),
  this.odrlOperator == 'isAllOf' ? sets.contains(roles, this.rightOperand) : sets.intersects(roles, this.rightOperand))
```

## Verifiable Credential helper functions

When using [Decentralized Claims (DCP)](../../../identity-hub/_index.md), the counterparty's verified credentials are
exposed to expressions as `ctx.agent.claims.vc`. The `decentralized-claims-cel` extension registers a set of
helper functions that make credential checks concise and safe. All of them are **null- and shape-safe**: a
missing key, an absent credential, or a wrongly-typed value yields "no match" rather than an evaluation error.

Without the helpers, a credential check is a nested `filter`/`exists` expression:

```
ctx.agent.claims.vc.filter(c, c.type.exists(t, t == 'MembershipCredential'))
                   .exists(c, c.credentialSubject.exists(cs, cs.memberOf == 'Catena-X'))
```

With the helpers, the same check reads:

```
ctx.agent.claims.vc.withType('MembershipCredential').hasClaim('memberOf', 'Catena-X')
```

### The credential shape

Each entry in `ctx.agent.claims.vc` is a map with these keys:

| Key                 | Type                | Notes                                                        |
|---------------------|---------------------|--------------------------------------------------------------|
| `id`                | string              |                                                              |
| `type`              | list of strings     |                                                              |
| `@context`          | list of strings     |                                                              |
| `issuer`            | map                 | `{ id, ...additionalProperties }`                            |
| `issuanceDate`      | string (ISO-8601)   |                                                              |
| `expirationDate`    | string (ISO-8601)   | present only if the credential declares one                  |
| `credentialSubject` | list of maps        | each is the subject's claims, with its `id` merged in        |

### Available functions

The functions below take the credential list (`ctx.agent.claims.vc`) as their receiver:

| Function                   | Result | Meaning                                                         |
|----------------------------|--------|-----------------------------------------------------------------|
| `withType(t)`              | list   | credentials whose `type` contains `t`                           |
| `withContext(c)`           | list   | credentials whose `@context` contains `c`                       |
| `withIssuer(id)`           | list   | credentials issued by `id`                                      |
| `valid()`                  | list   | credentials already issued and not expired                      |
| `hasCredential(t)`         | bool   | whether any credential has type `t`                             |
| `hasClaim(name)`           | bool   | whether any subject has a claim `name`                          |
| `hasClaim(name, value)`    | bool   | whether any subject's claim `name` equals `value`               |
| `claim(name)`              | dyn    | the first value of subject claim `name`, or `null`              |
| `claims(name)`             | list   | all values of subject claim `name`                              |

`withType`, `withIssuer`, `withContext`, and `valid` return a filtered list, so they chain:
`ctx.agent.claims.vc.valid().withType('MembershipCredential').hasClaim('status', 'active')`.

A matching set of single-credential overloads (`hasType`, `hasContext`, `hasClaim`, `claim`, `valid`) take a
single credential as receiver, so they compose with the standard CEL macros:

```
ctx.agent.claims.vc.exists(c, c.hasType('MembershipCredential') && c.valid())
```

`claim`/`hasClaim` names may be **dotted paths** to reach nested subject claims (`degree.type`). The whole name
is tried as a literal key first, so credential claim keys that are themselves IRIs (and contain dots) remain
addressable.

`valid()` mirrors the credential validity rule applied by the verification pipeline (a credential is valid once
issued and until it expires). In the standard DCP flow credentials have already been validated before reaching
the policy engine, so `valid()` is a defence-in-depth check.

## End-to-end example

Enforcing "the counterparty must present a valid, active membership credential" takes two objects that share a
left operand.

First, register the CEL expression ([celexpression.membership.json](./celexpression.membership.json)):

```json
{
  "@context": [
    "https://w3id.org/edc/connector/management/v2"
  ],
  "@type": "CelExpression",
  "leftOperand": "https://w3id.org/example/credentials/MembershipCredential",
  "expression": "ctx.agent.claims.vc.valid().withType('MembershipCredential').hasClaim('status', 'active')",
  "description": "Requires a valid MembershipCredential whose subject status is active",
  "scopes": [
    "catalog",
    "contract.negotiation",
    "transfer.process"
  ]
}
```

Then reference the same left operand from a policy constraint
([policy.cel.membership.json](./policy.cel.membership.json)):

```json
{
  "@context": [
    "https://w3id.org/edc/connector/management/v2"
  ],
  "@type": "PolicyDefinition",
  "policy": {
    "@type": "Set",
    "permission": [
      {
        "action": "use",
        "constraint": {
          "leftOperand": "https://w3id.org/example/credentials/MembershipCredential",
          "operator": "eq",
          "rightOperand": "active"
        }
      }
    ]
  }
}
```

When this policy is evaluated in any of the declared scopes, the engine finds the CEL expression by its left
operand and evaluates it against the counterparty's credentials. Because the expression's `scopes` include
`catalog`, `contract.negotiation`, and `transfer.process`, the same rule is enforced when the catalog is
requested, when a contract is negotiated, and when a transfer starts.

## Configuration

| Setting                                 | Default   | Description                                                                         |
|-----------------------------------------|-----------|-------------------------------------------------------------------------------------|
| `edc.policy.cel.cache.ttl.ms`           | `5000`    | How long the registered expressions are kept in memory, see [Tuning](../../../tuning/_index.md#policy-evaluation) |
| `edc.policy.cel.expressions.<alias>.*`  |           | Expressions loaded at start-up, see [Loading expressions from configuration](#loading-expressions-from-configuration) |
| `edc.sql.store.cel.datasource`          | `default` | The datasource used by the SQL expression store, when the SQL store is used          |

## Partners

In multi-participant runtimes, `ctx.partners` gives expressions access to the partners and partner groups of the
participant context, e.g. `ctx.partners.byIdentity(ctx.agent.id).inGroup('gold')`, see
[Partners and Partner Groups](../partners/_index.md).

## Extending with custom functions

The Verifiable Credential helpers are themselves custom functions registered by the `decentralized-claims-cel`
extension — you can add your own the same way. This is a developer task; see the
[contributor documentation](../../../../for-contributors/control-plane/entities/_index.md#27-common-expression-language-cel-policy-functions)
for how to implement and register a `CelFunction`. The names of the functions added by the
[extension libraries](#extension-libraries) are reserved: a custom function cannot reuse them.
