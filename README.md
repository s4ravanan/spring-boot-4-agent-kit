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

## Folder Structure

```text
spring-boot-4-agent-kit/
├── AGENTS.md                                    # Always-on rules (Copilot, Codex, Antigravity)
├── README.md                                    # This guide (optional to copy into your repo)
├── .agents/
│   └── skills/                                  # On-demand skills (Copilot, Codex, Antigravity)
│       ├── modular-hexagonal/SKILL.md
│       ├── architecture-fitness-functions/
│       │   ├── SKILL.md
│       │   └── references/architecture-tests.md
│       ├── spring-boot-4-jdk25/SKILL.md
│       ├── jpa-dual-db/SKILL.md
│       ├── security-oidc-rbac/SKILL.md
│       ├── testing-boot4/SKILL.md
│       └── maven-verify/SKILL.md
└── .github/
    └── agents/                                  # Optional thin wrappers for GitHub Copilot picker
        ├── spring-engineer.agent.md
        ├── architecture-reviewer.agent.md
        ├── security-reviewer.agent.md
        └── maven-fixer.agent.md
```

## How to Use in Your Project

1. Copy `AGENTS.md` and `.agents/` into the **root** of your Spring Boot repository.
2. *(Optional — GitHub Copilot only)* Copy `.github/agents/` into your repo root to get the 4 pre-configured roles in Copilot's agent picker.
3. Open `AGENTS.md` and update any placeholders (e.g., your migration tool — Flyway vs Liquibase — and your OIDC provider claim format).
4. Commit these files to Git so your whole team shares the same behavior across tools.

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
