# Spring Boot 4.1+ / JDK 25 Agent Kit

Platform-agnostic rules, skills, and thin agent wrappers for **GitHub Copilot**, **OpenAI Codex**, and **Antigravity**.

Stack covered:
- **JDK 25** (LTS)
- **Spring Boot 4.1.x+** (Spring Framework 7, Spring Security 7, Jakarta EE 11, Hibernate 7, Jackson 3, JSpecify)
- **Maven** (`./mvnw` / `mvnw.cmd`)
- **Dual DB:** MySQL & PostgreSQL via JPA (Hibernate 7)
- **Auth:** OpenID Connect (OIDC) + RBAC
- **Architecture:** Modular Monolith (Spring Modulith 2.x) + Hexagonal Architecture (Ports & Adapters)
- **Standards:** Clean Code

## Skill catalog and rollout status

The kit includes **21 core skills, 7 optional extensions, and 5 workflow skills**. Each phase tracks the guidance available in this repository. Application tests, infrastructure, and deployment configuration live in the consuming project.

| Phase | Status | Skills | Guides |
| --- | --- | ---: | --- |
| Existing foundation | Included | 7 | [spring-boot-4-jdk25](.agents/skills/spring-boot-4-jdk25/SKILL.md) · [modular-hexagonal](.agents/skills/modular-hexagonal/SKILL.md) · [architecture-fitness-functions](.agents/skills/architecture-fitness-functions/SKILL.md) · [jpa-dual-db](.agents/skills/jpa-dual-db/SKILL.md) · [security-oidc-rbac](.agents/skills/security-oidc-rbac/SKILL.md) · [testing-boot4](.agents/skills/testing-boot4/SKILL.md) · [maven-verify](.agents/skills/maven-verify/SKILL.md) |
| 1 · Engineering foundations | Complete | 5 | [java-clean-code](.agents/skills/java-clean-code/SKILL.md) · [domain-driven-design](.agents/skills/domain-driven-design/SKILL.md) · [architecture-decision-records](.agents/skills/architecture-decision-records/SKILL.md) · [api-design](.agents/skills/api-design/SKILL.md) · [database-migrations](.agents/skills/database-migrations/SKILL.md) |
| 2 · Enterprise application patterns | Complete | 4 | [java-concurrency](.agents/skills/java-concurrency/SKILL.md) · [spring-modulith-events](.agents/skills/spring-modulith-events/SKILL.md) · [resilience-patterns](.agents/skills/resilience-patterns/SKILL.md) · [database-performance](.agents/skills/database-performance/SKILL.md) |
| 3 · Cloud-native engineering | Complete | 5 | [docker-patterns](.agents/skills/docker-patterns/SKILL.md) · [kubernetes-springboot](.agents/skills/kubernetes-springboot/SKILL.md) · [deployment-patterns](.agents/skills/deployment-patterns/SKILL.md) · [observability](.agents/skills/observability/SKILL.md) · [production-readiness](.agents/skills/production-readiness/SKILL.md) |
| 4 · Optional extensions | Complete | 7 | [redis-patterns](.agents/skills/redis-patterns/SKILL.md) · [kafka-patterns](.agents/skills/kafka-patterns/SKILL.md) · [helm-patterns](.agents/skills/helm-patterns/SKILL.md) · [gitops-patterns](.agents/skills/gitops-patterns/SKILL.md) · [terraform-patterns](.agents/skills/terraform-patterns/SKILL.md) · [java-performance](.agents/skills/java-performance/SKILL.md) · [api-contract-testing](.agents/skills/api-contract-testing/SKILL.md) |
| Workflow skills | Complete | 5 | [spec-and-grill](.agents/skills/spec-and-grill/SKILL.md) · [plan-and-slice](.agents/skills/plan-and-slice/SKILL.md) · [tdd-workflow](.agents/skills/tdd-workflow/SKILL.md) · [review-and-verify](.agents/skills/review-and-verify/SKILL.md) · [terse-mode](.agents/skills/terse-mode/SKILL.md) *(opt-in)* |

### Choosing skills for a task

Start with the relevant guide in `.agents/skills/<name>/SKILL.md`. Follow its references when a change crosses a boundary. Use Phase 4 extensions when the project uses that technology or the task calls for it.

| Task | Start with | Check next |
| --- | --- | --- |
| Add order cancellation | `domain-driven-design` and `modular-hexagonal` | `spring-modulith-events` for inventory release and `architecture-fitness-functions` for boundaries |
| Rename a populated column | `database-migrations` | `jpa-dual-db` for both engines and `deployment-patterns` for mixed versions |
| Investigate slow requests | `observability` | `database-performance` for SQL or `java-performance` for JVM evidence |
| Roll out an image change | `docker-patterns` and `kubernetes-springboot` | `production-readiness` and the project's deployment workflow |

## How to Use in Your Project

1. Copy `AGENTS.md`, `.agents/`, and optionally `docs/` (`GLOSSARY.md` template) into the **root** of your Spring Boot repository.
2. *(Optional — GitHub Copilot only)* Copy `.github/agents/` into your repo root to get the 4 pre-configured roles in Copilot's agent picker.
3. Open `AGENTS.md` and update any placeholders (e.g., your migration tool — Flyway vs Liquibase — and your OIDC provider claim format).
4. Commit these files to Git so your whole team shares the same behavior across tools.

## Optional External Companion Tools

Install separately only when needed (do **not** duplicate them into `.agents/skills/`):

- **Large codebase structural graph (`safishamsi/graphify`):** `pipx install graphifyy && graphify install`, then run `/graphify .` inside an agent session to generate `graphify-out/GRAPH_REPORT.md` alongside Spring Modulith.
- **Global terse replies (`JuliusBrussee/caveman`):** `npx skills add JuliusBrussee/caveman -g` as a personal opt-in across tools (this kit also includes an opt-in `terse-mode` skill triggered only when explicitly asked).
- **Onboarding visual tours (`Lum1104/Understand-Anything`):** Optional interactive graph and business-domain walkthroughs when onboarding engineers.
- **Frontend UI (only if adding a UI later):** `pbakaus/impeccable` or `nextlevelbuilder/ui-ux-pro-max-skill`.

## Architectural fitness functions

Use [architecture-fitness-functions](.agents/skills/architecture-fitness-functions/SKILL.md) when adding a module, moving a package, or reviewing an architectural change. The skill covers ArchUnit rules, Spring Modulith verification, security, database portability, query counts, and project-specific quality thresholds.

To enforce these rules in a Spring Boot project, adapt the [Java test examples](.agents/skills/architecture-fitness-functions/references/architecture-tests.md) under `src/test/java`, check the test dependencies, and run `./mvnw verify` or `.\mvnw.cmd verify` in PowerShell. Confirm that CI runs the tests and fails on violations.

## Compatibility

| Tool | `AGENTS.md` | `.agents/skills/*/SKILL.md` | Custom Agent Wrappers |
| :--- | :---: | :---: | :--- |
| **GitHub Copilot** | Native | Native | `.github/agents/*.agent.md` (included) |
| **OpenAI Codex** | Native | Native | Uses `AGENTS.md` + skills directly |
| **Antigravity** | Native | Native | Uses `AGENTS.md` + skills directly (or subagents/plugins) |

## Tip

Keep `.agents/skills/` as your **single source of truth**. Don't duplicate skills into `.github/skills/` or `.claude/skills/`. Only add new rules when you catch an AI tool repeating the same mistake twice.
