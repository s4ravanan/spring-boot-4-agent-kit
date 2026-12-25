---
name: gitops-patterns
description: "Use for Git-managed Kubernetes environments, Argo CD or Flux reconciliation, promotion across environments, sync failures, drift diagnosis, and recovery."
---

# GitOps delivery and drift management

## Trace ownership

Identify the controller, Git source, tracked revision, path or chart, environment overlays, cluster, and namespace. Determine whether the application definition is itself generated. Record which controller owns each resource and any fields managed by autoscaling or admission.

## Review a desired-state change

1. Map the verified build to an immutable image digest. Keep environment differences explicit. For Helm sources, render the [chart](../helm-patterns/SKILL.md) with the same values and precedence as the controller.
2. Compare the intended manifest with the current desired and observed state. Highlight removals, renamed resources, immutable fields, namespace changes, and dependencies such as CRDs or schema migrations.
3. Review automatic sync, pruning, and self-healing settings. Determine whether merging the proposed change immediately triggers a rollout. Preserve secret references and existing reconciliation policy.
4. Promote the reviewed revision through the repository's release process. Verify the controller has observed the expected commit, the workload runs the intended digest, and service checks pass.

## Diagnose and recover

For drift, distinguish rendering errors, access failures, conflicting field managers, failed health checks, and an unexpected source revision. Correct the source of truth. Keep ignored differences narrow and explain the owning controller.

For recovery, identify a compatible known-good revision and revert the desired state through Git. Check database compatibility, reconciliation, and [release signals](../deployment-patterns/SKILL.md). Report outstanding drift and its owner.

[Argo CD automated sync behavior](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
