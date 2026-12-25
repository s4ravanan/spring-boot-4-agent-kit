---
name: deployment-patterns
description: "Use for Spring Boot CI/CD workflows, artifact promotion, rolling releases, canaries, blue-green traffic switches, release verification, and recovery planning."
---

# Release pipelines and rollback

## Build and promote

1. Identify the existing CI system, deployment controller, artifact registry, target environment, and release owner. Trace a release from source revision to image digest.
2. Require [wrapper verification](../maven-verify/SKILL.md), both database suites, architectural fitness functions, and project-defined scans. Confirm failed checks stop promotion.
3. Build the [container](../docker-patterns/SKILL.md) once. Promote the same digest through environments. Keep configuration and secrets environment-specific. Serialize conflicting promotions to the same target.
4. Check old and new code against the transitional schema, API contract, and event formats. Sequence [schema expansion](../database-migrations/SKILL.md) before code that depends on it. Assign migration execution to a single coordinated mechanism.

## Choose the rollout

| Strategy | Precondition | Recovery |
| --- | --- | --- |
| Rolling | Versions can coexist and capacity supports surge | Stop progression and restore the previous digest. |
| Canary | Traffic can be isolated and compared against a baseline | Shift traffic away from the canary. |
| Blue-green | Both environments can operate against compatible data | Switch routing back while the old environment is healthy. |

## Verify and recover

Define the observation window and stop conditions from service objectives. Compare readiness, user-facing errors, latency, queue lag, and a representative business transaction to the prior revision. Check both the running digest and desired configuration.

For [GitOps](../gitops-patterns/SKILL.md), restore the previous desired state in Git. Check schema compatibility and outstanding messages before reverting application code. Use a forward repair when old code can no longer read new data. Record the resulting revision and recovery evidence.
