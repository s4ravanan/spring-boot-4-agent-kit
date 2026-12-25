---
name: terraform-patterns
description: "Use when reviewing or changing Terraform modules, providers, state boundaries, infrastructure plans, environment configuration, or resources supporting a Spring Boot service."
---

# Terraform infrastructure changes

## Locate the target

Identify the root module, provider constraints and lock file, backend, workspace, account, region, and variable sources. Trace dependencies from the requested application change to the resources it needs. Check whether another controller already owns the same settings.

## Prepare a minimal change

- Keep module inputs typed and validate important combinations. Expose only required outputs. Reference managed identity and secret stores. Treat state, plan files, and diagnostic output as sensitive.
- Preserve stable resource addresses. For refactors, check whether a `moved` block can preserve identity. Inspect every replacement, especially databases, volumes, network boundaries, and service accounts.
- Retain configured state locking and environment isolation. Keep generated local state and saved plans out of version control.

## Validate and review

From the intended root use `terraform fmt -check -recursive`. In a disposable working directory use `terraform init -backend=false` with the project's pinned providers, then `terraform validate`. Initialization may need registry access.

For an environment-specific plan use the project's initialized backend and authorized credentials. Verify the target and review adds, updates, replacements, and deletions. Explain unexpected drift and potential service interruption. Keep plan review separate from execution. A changed revision, state, or variable set requires a fresh review.

Report the target, validations performed, plan impact, and recovery approach. Coordinate application dependencies with [release sequencing](../deployment-patterns/SKILL.md).

[Terraform validate](https://developer.hashicorp.com/terraform/cli/commands/validate) · [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
