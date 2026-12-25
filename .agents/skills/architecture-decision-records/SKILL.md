---
name: architecture-decision-records
description: "Use when documenting an architectural trade-off, changing module ownership, choosing infrastructure, or superseding an existing architecture decision record (ADR)."
---

# Architecture decision records

## Record a decision

1. Search existing decisions and repository conventions. Link the requirement, affected modules, constraints, and evidence. If the question is still open, mark the record proposed.
2. Reuse the existing location and numbering. For a new collection, use `docs/adr/NNNN-short-title.md` and a small index. Check the next available number before writing.
3. Compare viable alternatives against the same criteria, including operational cost, dual-database behavior, consistency, and reversibility where relevant. Explain why the choice fits now.
4. Record approval only when evidenced. Preserve accepted history by linking a superseding decision in both directions and updating the index.

## Compact template

```markdown
# NNNN — Decision title

Status — Proposed
Date — YYYY-MM-DD
Owners — Team responsible for the outcome

## Context
What must change, which constraints apply, and what evidence supports them?

## Options
Compare the alternatives and the cost of keeping the current approach.

## Decision
What will the team do and which modules or contracts change?

## Consequences
Describe benefits, costs, failure modes, migration, and reversal.

## Verification
Link the test, metric, or review that checks the decision and the condition for revisiting it.
```

For example, an event delivery decision should specify the owner of retries, the acceptable delay, and how duplicates are handled. Link the corresponding [fitness function](../architecture-fitness-functions/SKILL.md). Verify all referenced files and decision numbers before delivery.
