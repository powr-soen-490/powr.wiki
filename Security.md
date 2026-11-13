### 1. Data Classification & Perimeter Defense
* **Zero customer PII ingestion:** POWR restricts ingestion to sales line items, menu items, timestamps and aggregate totals. Customer names, card numbers, CVVs and billing addresses are never stored, to comply with PIPEDA and Quebec Law 25. The internal POS models only define item-level fields (menu items, sale lines, stock) ([#46](https://github.com/powr-soen-490/powr/issues/46), [PR #139](https://github.com/powr-soen-490/powr/pull/139)) [confirm: no customer fields in the models].
* **Tenant isolation:** every request is scoped to a restaurant by the authorization dependency and owner guard, so one restaurant's data is never reachable from another restaurant's account ([#41](https://github.com/powr-soen-490/powr/issues/41), [PR #131](https://github.com/powr-soen-490/powr/pull/131)). Cross-restaurant integration tests verify this on every CI run ([#44](https://github.com/powr-soen-490/powr/issues/44), [PR #134](https://github.com/powr-soen-490/powr/pull/134)).

### 2. Authentication, Secrets & API Security
* **Passwords:** hashed with Argon2id, checked against a password policy, with login rate limiting isolated per restaurant ([#40](https://github.com/powr-soen-490/powr/issues/40), [PR #130](https://github.com/powr-soen-490/powr/pull/130)). Unit tests cover hashing, the policy and the rate limiter ([PR #134](https://github.com/powr-soen-490/powr/pull/134)).
* **Sessions:** session cookie with the `Secure` flag set automatically outside local development ([38c5e1f](https://github.com/powr-soen-490/powr/commit/38c5e1f)); session IDs are validated as UUIDs before any database query ([8aed59a](https://github.com/powr-soen-490/powr/commit/8aed59a)).
* **POS credentials:** the Toast refresh token and client secret are encrypted at rest with AES-256-GCM, with token refresh and a *needs-reconnect* state when a token stops working ([#48](https://github.com/powr-soen-490/powr/issues/48), [c30a6bc](https://github.com/powr-soen-490/powr/commit/c30a6bc)). The encryption key comes from the environment; the placeholder in `.env.example` is commented out so it can't be used by accident ([4a7eaff](https://github.com/powr-soen-490/powr/commit/4a7eaff)).
* **Environment secrets:** production and staging keys live only in the Vercel and Render environment settings, never in the repo. `.gitignore` blocks `.env`, `.env.local` and similar files.
* **Access control:** the owner guard restricts restaurant settings and POS integration to owners, and users must accept the EULA before using the app ([#39](https://github.com/powr-soen-490/powr/issues/39), [#41](https://github.com/powr-soen-490/powr/issues/41)). Separate *Kitchen Staff / Manager* permissions are planned on top of the existing memberships table.

### 3. CI/CD Security Scanning
* **Dependency scanning:** runs on every pull request and flags vulnerable packages before they reach `master` ([#140](https://github.com/powr-soen-490/powr/issues/140), [PR #146](https://github.com/powr-soen-490/powr/pull/146)) [confirm: tool used].
* **Static analysis (SAST):** CodeQL on pull requests to catch OWASP Top 10 issues [confirm: enabled, or still planned].
* **Secret scanning:** GitHub Secret Scanning under *Settings > Code security* [confirm: enabled].

### 4. Implementation Status

| Control | Status | Code |
|---|---|---|
| Tenant isolation | Done | [PR #131](https://github.com/powr-soen-490/powr/pull/131), tests in [PR #134](https://github.com/powr-soen-490/powr/pull/134) |
| Argon2id hashing, password policy, rate limiting | Done | [PR #130](https://github.com/powr-soen-490/powr/pull/130) |
| Secure session cookies | Done | [38c5e1f](https://github.com/powr-soen-490/powr/commit/38c5e1f) |
| AES-256-GCM credential encryption | Done | [#48](https://github.com/powr-soen-490/powr/issues/48) |
| Dependency scanning | Done | [PR #146](https://github.com/powr-soen-490/powr/pull/146) |
| Staff vs owner roles | Planned | Release 2 |
| SAST / secret scanning | [confirm] | |

The original strategy was set in [Issue #3 - Spike: Secret Management & Data Isolation Strategy](https://github.com/powr-soen-490/powr/issues/3).
