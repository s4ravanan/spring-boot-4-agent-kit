---
name: kubernetes-springboot
description: "Use when writing or diagnosing Kubernetes manifests for Spring Boot, including Actuator probes, rollout safety, pod termination, resource sizing, workload identity, HPA, and disruption budgets."
---

# Spring Boot workloads on Kubernetes

## Connect probes to application behavior

Confirm the application's context path, management port, Actuator configuration, and security matchers. By default the probe groups use `/actuator/health/liveness` and `/actuator/health/readiness` when enabled. With a separate management port, enable `management.endpoint.health.probes.add-additional-paths=true` to probe the main server.

Example container fragment for the additional paths, assuming the root context. Set timing and failure thresholds from measured startup and recovery times.

```yaml
ports:
  - name: http
    containerPort: 8080
startupProbe:
  httpGet:
    path: /livez
    port: http
livenessProbe:
  httpGet:
    path: /livez
    port: http
readinessProbe:
  httpGet:
    path: /readyz
    port: http
```

Keep shared dependencies out of liveness. Include a dependency in readiness only if losing it should remove this replica from traffic. Check that probes return a health status without login redirects or sensitive details.

## Size and protect the workload

- Set resource requests from measurements. Allow memory for heap, native allocations, thread stacks, and direct buffers. Account for HPA maximum replicas and rollout surge when sizing database pools.
- Use a dedicated service account with minimum permissions. Disable token mounting when unnecessary. Use non-root execution, restricted capabilities, and secret references. Check writable temporary paths.
- Coordinate readiness, rolling update surge and unavailability, and voluntary disruptions. Budget termination grace for pre-stop work, routing delay, and all shutdown phases. Verify in-flight work drains before forced termination.

## Verify

Render manifests and inspect selectors, target ports, configuration references, and image digest. In a test environment exercise cold startup, dependency outage, recovery, and pod replacement under traffic. Inspect events, previous logs, and termination reasons before tuning probes.

[Boot probes](https://docs.spring.io/spring-boot/4.1/reference/actuator/endpoints.html) · [Graceful shutdown](https://docs.spring.io/spring-boot/4.1/reference/web/graceful-shutdown.html) · [Kubernetes probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
