### 1. Data Classification & Perimeter Defense
* **Zero customer PII ingestion:** POWR restricts ingestion to sales line items, menu items, timestamps and aggregate totals. Customer names, card numbers, CVVs and billing addresses are never stored, to comply with PIPEDA and Quebec Law 25. The internal POS models only define item-level fields (menu items, sale lines, stock) ([#46](https://github.com/powr-soen-490/powr/issues/46), [PR #139](https://github.com/powr-soen-490/powr/pull/139)). Checked: the internal models in `integrations/pos/models.py` and the import tables have no customer name, email, phone or card fields, and an allow-list mapper drops everything else Toast sends. A test checks that no PII reaches the database ([PR #177](https://github.com/powr-soen-490/powr/pull/177)).
* **Tenant isolation:** every request is scoped to a restaurant by the authorization dependency and owner guard, and every restaurant-owned table (memberships, invites, POS connections, menus, sales, import jobs) has a `restaurant_id` that every query filters by ([#41](https://github.com/powr-soen-490/powr/issues/41), [PR #131](https://github.com/powr-soen-490/powr/pull/131)). Sales lines can only reference an order of the same restaurant, enforced by a database constraint. Cross-restaurant integration tests verify this on every CI run ([#44](https://github.com/powr-soen-490/powr/issues/44), [PR #134](https://github.com/powr-soen-490/powr/pull/134)).
  * **Known gap:** the encrypted Toast login (`pos_credentials`) has no `restaurant_id` yet; there is one Toast login for the whole app, and the credential routes only check that the caller is an owner of *some* restaurant. Fix planned: add `restaurant_id`, filter every query by it, and add a tenant isolation test for the credential routes.

### 2. Authentication, Secrets & API Security
* **Passwords:** hashed with Argon2id, checked against a password policy, with login rate limiting ([#40](https://github.com/powr-soen-490/powr/issues/40), [PR #130](https://github.com/powr-soen-490/powr/pull/130)). Unit tests cover hashing, the policy and the rate limiter ([PR #134](https://github.com/powr-soen-490/powr/pull/134)). Login checks unknown emails against a dummy hash, so response time doesn't reveal which emails have accounts.
  * **Known gap:** the rate limiter reads the client IP from the `X-Forwarded-For` header, which a client can fake to avoid the lockout. Fix planned: only trust the address added by our own proxy (Render) ([LLL #174](https://github.com/powr-soen-490/powr/issues/174)).
* **Sessions:** session cookie with the `Secure` flag set automatically outside local development ([38c5e1f](https://github.com/powr-soen-490/powr/commit/38c5e1f)); session IDs are validated as UUIDs before any database query ([8aed59a](https://github.com/powr-soen-490/powr/commit/8aed59a)); the session is checked against the database on every request, so a removed membership loses access immediately.
  * **Known gap:** logged-out sessions and failed-login counts are kept in memory, so they reset when the server restarts. Fix planned: store them in the database ([LLL #174](https://github.com/powr-soen-490/powr/issues/174)).
* **POS credentials:** the Toast refresh token and client secret are encrypted at rest with AES-256-GCM, with token refresh and a *needs-reconnect* state when a token stops working ([#48](https://github.com/powr-soen-490/powr/issues/48), [c30a6bc](https://github.com/powr-soen-490/powr/commit/c30a6bc)). The encryption key comes from the environment; the placeholder in `.env.example` is commented out so it can't be used by accident ([4a7eaff](https://github.com/powr-soen-490/powr/commit/4a7eaff)).
* **Environment secrets:** production and staging keys live only in the Vercel and Render environment settings, never in the repo. `.gitignore` blocks `.env`, `.env.local` and similar files. The app refuses to start in staging or production with the development secret key, with insecure cookies, or with recorded Toast data turned on.
* **Access control:** the owner guard restricts restaurant settings and POS integration to owners, and users must accept the EULA before using the app ([#39](https://github.com/powr-soen-490/powr/issues/39), [#41](https://github.com/powr-soen-490/powr/issues/41)). The `kitchen_manager` role exists in the memberships table and is refused on owner-only routes (tested); inviting kitchen managers is U-S #2, planned for Release 2.

### 3. CI/CD Security Scanning
* **Dependency scanning:** runs on every pull request and flags vulnerable packages before they reach `master` ([#140](https://github.com/powr-soen-490/powr/issues/140), [PR #146](https://github.com/powr-soen-490/powr/pull/146)). Tools: `pip-audit` for the backend and `npm audit` for the frontend. It runs on every pull request (warning only) and daily on `master`, where new findings open an issue automatically (for example [#178](https://github.com/powr-soen-490/powr/issues/178)).
* **Static analysis (SAST):** Ruff (including the bugbear rules for likely bugs) and strict mypy run on every pull request; Ruff's security rules (`S`, from Bandit) are not enabled yet. The repository is also connected to [SonarCloud](https://sonarcloud.io/summary/new_code?id=powr-soen-490_powr) (quality gate badge in the README). CodeQL is **not enabled yet**; planned for Release 2 to catch OWASP Top 10 issues.
* **Secret scanning:** the Release 1 review found no real secrets in the repository or its history. GitHub Secret Scanning with push protection is **to be turned on** under *Settings > Code security*.

### 4. Implementation Status

| Control | Status | Code |
|---|---|---|
| Tenant isolation (accounts, POS connections, menus, sales, imports) | Done | [PR #131](https://github.com/powr-soen-490/powr/pull/131), tests in [PR #134](https://github.com/powr-soen-490/powr/pull/134) |
| Tenant isolation for POS credentials | **Gap, fix planned (Release 2)** | `pos_credentials` needs a `restaurant_id` |
| Argon2id hashing, password policy, rate limiting | Done | [PR #130](https://github.com/powr-soen-490/powr/pull/130) |
| Rate limit can't be bypassed with a fake `X-Forwarded-For` | **Gap, fix planned (Release 2)** | [#174](https://github.com/powr-soen-490/powr/issues/174) |
| Logout and failed-login count survive a restart | **Gap, fix planned (Release 2)** | [#174](https://github.com/powr-soen-490/powr/issues/174) |
| Secure session cookies | Done | [38c5e1f](https://github.com/powr-soen-490/powr/commit/38c5e1f) |
| AES-256-GCM credential encryption | Done | [#48](https://github.com/powr-soen-490/powr/issues/48) |
| Dependency scanning (`pip-audit`, `npm audit`) | Done | [PR #146](https://github.com/powr-soen-490/powr/pull/146) |
| No customer PII stored | Done | [PR #139](https://github.com/powr-soen-490/powr/pull/139), test in [PR #177](https://github.com/powr-soen-490/powr/pull/177) |
| Owner-only routes refuse kitchen managers | Done | [PR #131](https://github.com/powr-soen-490/powr/pull/131) |
| Inviting kitchen managers (U-S #2) | Planned | Release 2 |
| CodeQL (SAST) | Planned | Release 2 |
| GitHub Secret Scanning and push protection | To turn on | Repository settings |

The original strategy was set in [Issue #3 - Spike: Secret Management & Data Isolation Strategy](https://github.com/powr-soen-490/powr/issues/3).
