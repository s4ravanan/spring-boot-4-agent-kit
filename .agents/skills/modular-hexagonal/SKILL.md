---
name: modular-hexagonal
description: Enforces Modular Monolith boundaries (Spring Modulith 2.x) and Hexagonal Architecture (Ports & Adapters) with Clean Code inside every module. Use when creating modules, features, use cases, ports, adapters, domain models, or refactoring package structure.
---

# Modular Monolith + Hexagonal Architecture

## Module Layout
Each direct subpackage under the root application package is a Spring Modulith logical module:

```text
<root-package>.<module>/
├── api/                         # Public contract (facades/inbound ports, DTO records, domain events)
└── internal/                    # Private to this module (enforced by Spring Modulith)
    ├── domain/                  # Pure Java: aggregates, entities, value objects, domain exceptions
    ├── application/
    │   ├── port/in/             # Inbound use-case interfaces + command/query records
    │   ├── port/out/            # Outbound port interfaces (repositories, external gateways, publishers)
    │   └── service/             # Use-case implementations (orchestration, @Transactional)
    └── adapter/
        ├── in/web/              # REST controllers, request/response records, web mappers
        ├── in/event/            # @ApplicationModuleListener handlers
        ├── out/persistence/     # JPA entities, Spring Data repositories, persistence adapters
        └── out/client/          # External RestClient / OIDC / messaging adapters
```

Spring Modulith exposes public types in the module base package by default. Declare the `api` subpackage as a named interface in its `package-info.java` and put public contracts there. Keep implementation types out of the module base package so they are never part of the default interface.

```java
@NamedInterface("api")
package com.example.app.orders.api;

import org.springframework.modulith.NamedInterface;
```

When a consuming module declares `allowedDependencies`, reference this named interface as `orders :: api`.

## Dependency Direction (Inward Only)
- `domain` depends on **nothing** (pure JDK only — no `org.springframework.*`, `jakarta.persistence.*`, `tools.jackson.*`, or Lombok).
- `application` depends only on `domain` (and `api` contracts/events).
- `adapter` depends on `application.port.*` and `domain`.
- Adapters never call each other directly (e.g., web adapter calls inbound port, never persistence adapter or repository).
- Cross-module interaction is allowed **only** via another module's `api` package or published domain events (`@ApplicationModuleListener`). Never import another module's `internal.*` package.

## Clean Code Standards
- Model commands, queries, results, DTOs, value objects, and domain events as immutable Java `record`s.
- Validate domain invariants inside constructors or static factory methods (use JDK 25 flexible constructor bodies or compact record constructors).
- Keep controllers thin: validate request, map to command/query, call inbound port, map result to response. Zero business logic in controllers or JPA entities.
- Map explicitly between domain models, JPA entities, and REST DTOs. Keep mapping classes small, pure, and testable.
- Throw explicit, domain-meaningful exceptions from `domain`/`application`; translate them to RFC 9457 `ProblemDetail` in the web adapter (`@RestControllerAdvice`).
- Prefer small single-responsibility classes and methods with guard clauses (early returns) instead of deeply nested conditionals.
- Prefer passing explicit IDs across module boundaries rather than object references to another module's domain model.

## Cross-module events

Define [aggregate ownership](../domain-driven-design/SKILL.md) before choosing an event boundary. Follow [Spring Modulith event delivery](../spring-modulith-events/SKILL.md) for publication, retries, idempotency, and replay.

- Publish domain events from use-case services via Spring's `ApplicationEventPublisher` (or an outbound event port).
- Consume events in another module's `adapter/in/event` with `@ApplicationModuleListener` (transactional + async-safe with Spring Modulith's event publication registry when enabled).

## Documentation & Ubiquitous Language
- Keep shared domain vocabulary in `docs/GLOSSARY.md` (when present) and use the exact same terms across packages, classes, events, APIs, and tests.
- Record non-obvious module/boundary trade-offs using [architecture-decision-records](../architecture-decision-records/SKILL.md).

## Structural Verification
- Follow [architecture-fitness-functions](../architecture-fitness-functions/SKILL.md) for every new module or boundary change. Confirm module discovery and run `ApplicationModules.of(Application.class).verify()`.
- Extend ArchUnit checks for domain purity, dependency direction, adapter isolation, and public contracts. Include a regression case for the boundary being protected.
