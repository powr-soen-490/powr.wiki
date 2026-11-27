### Status: Updated after Release 1. What we were missing, how we acquired it, and what we are learning next

None of our prerequisite courses covered commercial POS APIs, demand forecasting, encrypted secret storage, or cloud deployment. This page records each knowledge gap, **how we actually acquired the knowledge** in Release 1, and the evidence. Each member's individual Life-Long Learning spike is tracked as an issue with the [`LLL` label](https://github.com/powr-soen-490/powr/issues?q=label%3ALLL).

## Knowledge acquired in Release 1

### 1. Restaurant POS APIs and data ingestion (Toast)
* **What we were missing:** how commercial POS systems give access to their data, how they authenticate, and how itemized checks, menus and modifiers are structured.
* **How we acquired it:**
  * Read the Toast Developer Portal documentation (authentication, Orders API, Menus API, Restaurants API, rate limits) during the POS spike ([#1](https://github.com/powr-soen-490/powr/issues/1)).
  * Explored the real endpoints in Postman with the stakeholder's credentials and saved example responses as test fixtures, then wrote a 30-day pull script ([#107](https://github.com/powr-soen-490/powr/issues/107)).
  * Audited a sample of Mykonos Grill's real Toast data to see which fields are filled in and how voids, refunds and modifiers appear ([#117](https://github.com/powr-soen-490/powr/issues/117)).
  * Walked through recipes and units with the stakeholder ([#118](https://github.com/powr-soen-490/powr/issues/118)).
* **What we learned that the docs didn't say clearly:** a sale after midnight belongs to the previous business day; voided lines must be kept and flagged, not dropped; Toast recommends at most 2 logins per hour, so tokens must be saved and reused.
* **Evidence:** `PosAdapter` and `ToastAdapter` ([PR #139](https://github.com/powr-soen-490/powr/pull/139), [PR #147](https://github.com/powr-soen-490/powr/pull/147)), business-day import ([PR #171](https://github.com/powr-soen-490/powr/pull/171)), token reuse ([PR #179](https://github.com/powr-soen-490/powr/pull/179)), and the team guide `docs/toast-integration.md`.

### 2. Testing against an external API without calling it
* **What we were missing:** how to test code that depends on a rate-limited partner API, in CI, without credentials.
* **How we acquired it:** studied the `httpx` mock transport (`MockTransport`) and pytest fixtures, then built a fake Toast server and a recorder that saves real responses with personal data scrubbed.
* **Evidence:** fake Toast server ([834702a](https://github.com/powr-soen-490/powr/commit/834702a)), recorded-response tests and rate-limit backoff ([PR #153](https://github.com/powr-soen-490/powr/pull/153)). A test fails the run if a real Toast request is made.

### 3. Secure authentication and secret storage
* **What we were missing:** current password-hashing practice, session security, and encrypting third-party credentials at rest.
* **How we acquired it:** the design came out of the secret-management spike ([#3](https://github.com/powr-soen-490/powr/issues/3)); we then studied the documentation of the libraries we adopted, `argon2-cffi` (Argon2id) and `cryptography` (AES-GCM), and fixed issues raised in code review (e.g. validating session IDs as UUIDs, [8aed59a](https://github.com/powr-soen-490/powr/commit/8aed59a)).
* **Evidence:** Argon2id hashing, password policy and rate limiting ([PR #130](https://github.com/powr-soen-490/powr/pull/130)), restaurant scoping ([PR #131](https://github.com/powr-soen-490/powr/pull/131)), AES-256-GCM credential vault ([PR #144](https://github.com/powr-soen-490/powr/pull/144)). See [[Security]].

### 4. Cloud deployment on free tiers
* **What we were missing:** how to host a FastAPI container and PostgreSQL for free, and deploy automatically from GitHub.
* **How we acquired it:** compared the official pricing and limits pages of Render, Railway, Fly.io, Vercel, Neon and Supabase (sources listed on [[Deployment Plan and Infrastructure]]), then built the pipeline.
* **Evidence:** hosting spike ([#5](https://github.com/powr-soen-490/powr/issues/5)), staging continuous delivery with a health check ([PR #141](https://github.com/powr-soen-490/powr/pull/141)).

### 5. Release engineering
* **What we were missing:** feature flags, automated versioning, and dependency vulnerability scanning.
* **How we acquired it:** Flagsmith documentation, Release Please and Conventional Commits specifications, `pip-audit` and `npm audit` documentation.
* **Evidence:** feature toggles ([PR #145](https://github.com/powr-soen-490/powr/pull/145)), Release Please and commitlint ([PR #151](https://github.com/powr-soen-490/powr/pull/151)), dependency scanner ([PR #146](https://github.com/powr-soen-490/powr/pull/146)).

## Knowledge we are acquiring for Release 2

### 6. Time-series demand forecasting
* **What we are missing:** forecasting restaurant demand, which has sparse sales, day-of-week patterns and holidays, and turning dish forecasts into ingredient demand.
* **How we are acquiring it:** a data exploration and baseline spike ([#51](https://github.com/powr-soen-490/powr/issues/51)) and individual LLL spikes on XGBoost forecasting ([#155](https://github.com/powr-soen-490/powr/issues/155), [#165](https://github.com/powr-soen-490/powr/issues/165)) and model retraining and versioning ([#164](https://github.com/powr-soen-490/powr/issues/164)).

## Individual Life-Long Learning spikes (Release 1)

| Member | Spike |
|---|---|
| Daniel2534 | [#157](https://github.com/powr-soen-490/powr/issues/157) Frontend data layer: data fetching, caching and typed API calls |
| darkexcution | [#158](https://github.com/powr-soen-490/powr/issues/158) POS integration and feature management: safely releasing the Toast menu API |
| dmoos42 | [#164](https://github.com/powr-soen-490/powr/issues/164) Model lifecycle: scheduled XGBoost retraining, model versioning and rollback |
| fuji2828 | [#180](https://github.com/powr-soen-490/powr/issues/180) Kitchen dashboard: fast loading on slow connections with Lighthouse CI and code splitting |
| gabrielshufelt | [#155](https://github.com/powr-soen-490/powr/issues/155) ML-driven demand forecasting with XGBoost |
| JeremyOroc | [#161](https://github.com/powr-soen-490/powr/issues/161) POS integration layer: one connection model for Toast and Square |
| katzmaria | [#162](https://github.com/powr-soen-490/powr/issues/162) Authentication subsystem: secure one-time invite links |
| RedSquirrels | [#165](https://github.com/powr-soen-490/powr/issues/165) ML forecasting: model training |
| Riasy7 | [#172](https://github.com/powr-soen-490/powr/issues/172) Recipe and inventory domain: temporal recipe versioning and unit conversion validation |
| rol3293 | [#163](https://github.com/powr-soen-490/powr/issues/163) POS integration: Square OAuth and sandbox setup |
| yassinehajou | [#174](https://github.com/powr-soen-490/powr/issues/174) Authentication subsystem: persistent session revocation and trusted client IP |

In Release 2, each member documents a learning pivot in a merged `[LLL]` pull request using the course's Life-Long Learning Log template.
