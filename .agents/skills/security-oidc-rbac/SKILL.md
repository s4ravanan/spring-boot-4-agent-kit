---
name: security-oidc-rbac
description: Guides Spring Security 7 configuration for OpenID Connect (OIDC), OAuth2 Resource Servers, and RBAC authorization. Use when configuring security filter chains, JWT claim mapping, roles/permissions, CORS, CSRF, method security, or authorization tests.
---

# Spring Security 7: OIDC & RBAC

## Spring Security 7 Rules
- Use **Lambda DSL** exclusively (`authorizeHttpRequests`, `oauth2ResourceServer`, `oauth2Login`, `exceptionHandling`, `sessionManagement`, `cors`, `csrf`). `.and()` and `authorizeRequests()` are removed.
- Use **`PathPatternRequestMatcher`** syntax (do not use middle wildcards like `/**/admin`). `AntPathRequestMatcher` and `MvcRequestMatcher` are removed.
- Custom `AuthorizationManager` implementations override `authorize(...)` (renamed from `check(...)`).
- Use `RestClient`-based OAuth2 token response clients / opaque token introspectors when customizing OAuth2 flows.
- Legacy `AccessDecisionManager` / `AccessDecisionVoter` APIs are removed from core; do not introduce them.
- Note that Spring Authorization Server is absorbed directly into Spring Security 7 (only include its config if this app itself acts as an Authorization Server).
- If serializing `Authentication` / tokens to JSON (sessions, Redis, DB), use **Jackson 3** (`JsonMapper.Builder` + `SecurityJacksonModules`).

## OIDC & RBAC Architecture
- **Default-deny:** Explicitly match protected routes and require their intended authentication, role, or permission. Permit only reviewed public endpoints, such as required health probes and login endpoints. End with `.anyRequest().denyAll()`. With multiple chains, use a final catch-all chain to deny requests outside their matchers.
- **Bearer JWT validation:** Validate the signature, `iss` (issuer), `exp`/`nbf` timestamps, and `aud` (audience). Externalize issuer URI, client IDs, and secrets via environment/configuration.
- **Centralized claim-to-authority mapping:** Map provider claims (e.g., `roles`, `realm_access.roles`, `groups`, `scope`) to `GrantedAuthority` (`ROLE_*` and/or `PERM_*`) in the security adapter. For a JWT resource server, configure a `JwtAuthenticationConverter`. For browser OIDC login, use a `GrantedAuthoritiesMapper` or a custom `OidcUserService`. Share the claim-to-authority policy when both modes use the same claims. Keep raw JWT parsing out of controllers and services.
- **Defense in depth:**
  - Coarse route-level rules in `SecurityFilterChain`.
  - Fine-grained RBAC with `@EnableMethodSecurity` and `@PreAuthorize("hasRole('...')")` / `@PreAuthorize("hasAuthority('...')")` on inbound ports/services.
  - Explicit resource-ownership checks for tenant/user-scoped resources to prevent IDOR/BOLA.
- **Session & CSRF discipline:**
  - For stateless bearer-token APIs: `SessionCreationPolicy.STATELESS`; CSRF may be disabled only because no ambient browser cookies authenticate requests.
  - For browser-based OIDC login (`oauth2Login`) with cookies: keep CSRF protection **enabled**.
- **Hexagonal separation:** Extract `Jwt`/`Authentication` in the web/security adapter into a pure-domain actor/principal record (e.g., `CurrentActor(ActorId id, Set<Role> roles, Set<Permission> permissions)`). Keep `org.springframework.security.*` out of `domain`.
- **Authentication and access errors:** For APIs, use RFC 9457 `ProblemDetail` for `401 Unauthorized` and `403 Forbidden` responses and preserve the applicable `WWW-Authenticate` challenge. For browser login, use the configured login redirect for unauthenticated requests. Keep internal claim details and stack traces out of responses. Keep bearer tokens and client secrets out of responses and logs.
