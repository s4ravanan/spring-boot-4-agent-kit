---
name: domain-driven-design
description: "Use for business modeling, bounded contexts, aggregate boundaries, value objects, invariants, domain services, and deciding which module owns a state transition."
---

# Domain-driven design in a modular monolith

## Map the business decision

1. Collect concrete examples from requirements, existing tests, and domain language. Identify the actor, command, preconditions, resulting fact, and cases that must fail.
2. Assign one module ownership of each mutable fact. Record how consumers see it through an API or event. Follow [modular hexagonal boundaries](../modular-hexagonal/SKILL.md).
3. Group state that must change atomically under one aggregate root. Reference other aggregates by ID. For rules spanning owners, define the acceptable delay and the response when a later step fails.

## Implement the model

- Give entities stable identity and value objects explicit validation and equality. Keep mutations behind intention-revealing methods. Use a domain service when a rule has no natural aggregate owner.
- Keep Spring and persistence concerns in application services and adapters. Supply time, generated IDs, and external facts explicitly. Rehydrate historical data without replaying creation side effects.
- Publish immutable past-tense facts through a [module event](../spring-modulith-events/SKILL.md) when another owner needs to react. Keep synchronous checks for decisions the caller requires before returning.

## Example and verification

For order cancellation, Orders owns the transition from paid to cancelled. Inventory owns stock release. Decide whether repeat cancellation returns the previous result or a conflict. Test both cancellation and shipment racing for the same version. Assert a rejected transition leaves state intact and publishes no event.

Use plain Jupiter tests for invariants and adapter tests for version conflicts on both engines. Capture an [ADR](../architecture-decision-records/SKILL.md) if the ownership or consistency model changes.
