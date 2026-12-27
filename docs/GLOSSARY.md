# Domain Glossary (Ubiquitous Language)

Use these exact terms across package names, classes, records, API contracts, database tables, events, and tests.

| Term | Definition | Owning Module | Avoid Synonyms |
| :--- | :--- | :--- | :--- |
| _Example: Order_ | _A customer's confirmed purchase request containing one or more line items._ | `ordering` | _Purchase, Cart (once confirmed)_ |
| _Example: Actor_ | _Authenticated identity extracted from an OIDC token (ID, roles, permissions)._ | `shared` / `identity` | _Raw Jwt/Principal inside domain_ |

## Rules
- Update this glossary whenever a new domain concept is introduced during `spec-and-grill`.
- Do not introduce conflicting names for the same concept across modules.
