---
name: docker-patterns
description: "Use when creating or reviewing Dockerfiles, Spring Boot buildpack images, Compose development services, container security, or image startup failures."
---

# Container images for Spring Boot

## Choose the build path

Inspect the Maven plugin configuration, current image pipeline, supported CPU architectures, and Java 25 runtime. Reuse the existing Dockerfile or Spring Boot buildpack strategy. Run [Maven verification](../maven-verify/SKILL.md) before packaging the release artifact.

- For buildpacks, confirm the builder supports the target JDK and platform. Check the resulting runtime version and image metadata.
- For Dockerfiles, copy the verified artifact into a minimal compatible runtime stage. If using layered archives, check the actual Boot plugin output and layer order. Use a narrow build context and exclude credentials, Git data, and unrelated artifacts.
- Use a non-root runtime user, explicit writable paths, and exec-form startup so termination signals reach the JVM. Supply build credentials through secret mounts. Inject runtime configuration externally.

## Local integration

Use isolated Compose services or Testcontainers with matching database versions. Give each engine separate storage. Wait for actual readiness before exercising migrations. Verify restart behavior with existing data and keep test resources independent of developer volumes.

## Verify the image

Inspect the image user and entrypoint. Start it with representative memory and CPU limits, confirm readiness, exercise a request, then send a normal termination signal and observe draining. Check logs for accidental secrets. Record the immutable image digest and available scan evidence for the [release workflow](../deployment-patterns/SKILL.md).

[Boot Dockerfiles](https://docs.spring.io/spring-boot/4.1/reference/packaging/container-images/dockerfiles.html) · [Cloud Native Buildpacks](https://docs.spring.io/spring-boot/4.1/reference/packaging/container-images/cloud-native-buildpacks.html) · [Docker build secrets](https://docs.docker.com/build/building/secrets/)
