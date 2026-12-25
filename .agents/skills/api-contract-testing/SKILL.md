---
name: api-contract-testing
description: "Use for OpenAPI or AsyncAPI changes, HTTP and event schema compatibility, consumer-driven contracts, generated clients, provider verification, or breaking-change detection."
---

# Consumer and provider contract tests

## Establish the contract

Find the authoritative versioned schema or consumer expectations, the last released baseline, supported clients, and existing verification tooling. Identify who owns updates. If specifications are generated, reproduce them from the source of truth before comparing versions.

## Test both directions

| Change | Regression case |
| --- | --- |
| New required request field | Submit a previously valid request without the new field. |
| Removed or nullable response property | Deserialize the new response using an older client's expectations. |
| New enum member | Exercise a consumer with exhaustive handling of previous values. |
| Event format change | Replay a retained old message and send a new message to supported older consumers. |

Check status, content type, headers, error bodies, authorization outcomes, pagination, and idempotency as applicable. Test absent fields separately from explicit nulls. Use sanitized fixtures with realistic boundary values.

## Run and evolve

- Verify the actual provider through Spring MVC or the messaging adapter using production serialization. Avoid mocking the mapping layer being tested. Check consumer behavior with representative responses and failures.
- Compare the released and proposed schemas in CI using the project's existing tools. Bind mandatory provider checks to [Maven verification](../maven-verify/SKILL.md). Confirm discovery and exercise a deliberately incompatible fixture in isolation.
- For breaking changes, describe affected consumers, coexistence strategy, rollout order, and removal criteria. Keep the [HTTP design](../api-design/SKILL.md) and [event contracts](../spring-modulith-events/SKILL.md) aligned with the published version.

[OpenAPI specification](https://spec.openapis.org/oas/latest.html)
