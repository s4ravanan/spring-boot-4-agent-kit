---
name: helm-patterns
description: "Use for creating, changing, or troubleshooting Helm charts, values schemas, template rendering, environment overrides, or Kubernetes manifest differences."
---

# Helm charts for Spring Boot

## Inspect the chart

Locate `Chart.yaml`, locked dependencies, shared helpers, values files, and the Helm version used by CI. Identify release name, namespace, Kubernetes version, and the owner of each setting. Preserve stable selectors and resource names across upgrades.

## Make overrides predictable

- Use safe defaults in `values.yaml` and minimal per-environment overrides. Validate required values, types, and ranges through `values.schema.json` where supported. Preserve intentional `false` and zero settings.
- Use a single source for the image digest, named ports, and labels. Reference existing secrets by name. Treat rendered manifests as sensitive when they contain secret material.
- Check [Spring Boot probes](../kubernetes-springboot/SKILL.md), configuration rollout behavior, service accounts, replica ownership under autoscaling, and graceful termination.

## Validate locally

Substitute the real chart location and a sanitized values file. Repeat for every supported environment and significant feature toggle.

```sh
helm lint ./chart -f ./chart/values-test.yaml
helm template orders ./chart --namespace orders-test -f ./chart/values-test.yaml
```

Compare rendered resources with the prior release. Check selector matches, duplicate names, service target ports, and references to missing objects. Local rendering cannot assess cluster admission policies. Use the project's cluster validation step when available. Hand the chart version and image digest to the [GitOps workflow](../gitops-patterns/SKILL.md).

[Helm lint](https://helm.sh/docs/helm/helm_lint/) · [Helm template](https://helm.sh/docs/helm/helm_template/)
