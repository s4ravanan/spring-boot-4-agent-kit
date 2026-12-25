---
name: api-design
description: "Use when designing or reviewing HTTP endpoints, request and response DTOs, pagination, idempotency, API versioning, compatibility, or RFC 9457 errors."
---

# REST API design for Spring MVC

## Define the contract

- Inspect existing routes and consumers. Choose resource names, HTTP methods, authorization, status codes, content types, and the behavior for repeated calls. Keep the published contract aligned with [contract tests](../api-contract-testing/SKILL.md).
- For example, `POST /orders` returns `201 Created` with a `Location` header. If retries are supported, scope the idempotency key by tenant and operation, compare a request fingerprint, and persist the outcome atomically with the write. Define how concurrent attempts and different payloads using the same key are handled.
- Bound collection sizes and allowlist filters and sort fields. Include a stable unique tie-breaker. For a cursor ordered by creation time and ID, resume using both values and the same sort direction. Define how an invalid or mismatched cursor fails.

## Implement the web adapter

- Validate request records with Jakarta Validation. Map only permitted fields to commands. Derive identity and tenant from the authenticated context. Apply [authorization and ownership rules](../security-oidc-rbac/SKILL.md).
- Return DTOs and use Jackson 3. Translate errors to `ProblemDetail` with a stable type, status, safe detail, and an application code. Keep security responses consistent with the authentication flow.
- Preserve documented wire names, nullability, and response semantics. Plan a migration for breaking changes and exercise older clients during rollout.

## Verify

Cover the happy path, validation, missing resources, conflicts, access denial, repeated writes, and page boundaries with [MVC and integration tests](../testing-boot4/SKILL.md). Verify headers and serialized bodies as well as status codes.
