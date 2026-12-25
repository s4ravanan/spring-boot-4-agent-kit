---
name: production-readiness
description: "Use for release reviews, go-live assessments, operational risk checks, or determining whether a specific Spring Boot revision is ready for an environment."
---

# Production readiness assessment

## Scope the assessment

Identify the exact revision, image digest, destination, dependencies, and change since the last successful release. Inspect current evidence from the build and target environment. Label missing or stale evidence explicitly. A readiness review produces findings and a release recommendation.

## Collect evidence

| Area | Evidence to examine |
| --- | --- |
| Correctness | Current wrapper verification reports, architecture rules, both database runs, compatibility with supported clients |
| Security | Role and ownership tests, secret handling, management endpoint exposure, image and dependency scan dispositions |
| Data | Upgrade rehearsal, recoverable backfill, restore evidence, rollback compatibility, event replay and duplicate handling |
| Capacity | Representative load, latency and error objectives, pod headroom, pool pressure, queue backlog and downstream limits |
| Recovery | Startup and shutdown under traffic, dependency outage behavior, release stop conditions, restoration owner and tested procedure |
| Operations | Dashboard links, actionable alerts, log redaction, operational owner, incident runbook |

Exercise the most consequential failure mode in an isolated environment where possible. Example — interrupt a consumer after a database commit and verify replay produces one business effect.

## Deliver the decision

Report each applicable check as passed, failed, or unverified. Link the evidence, revision, and observation time. For failures, give user impact, remediation, owner if known, and the exact retest. Identify release blockers using the project's criteria. Flag missing evidence for mandatory checks before recommending promotion.

Use [deployment-patterns](../deployment-patterns/SKILL.md) for the rollout and [observability](../observability/SKILL.md) for post-release signals.
