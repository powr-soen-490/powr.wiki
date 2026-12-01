A dated log of the engineering decisions we made, the experiments we ran, and what we learned. Each entry links to the issue, PR or commit where the work happened. Newest entries go at the bottom of each month. Add an entry whenever you make a decision, run an experiment, or something fails.

**Entry format:** date · what we were trying to find out or decide · what we did · result · link.

---

## September 2026

**Sep 9 · Choosing a project.** Brainstormed topics (road maintenance tracking, B2B SaaS tooling). Each member proposed an idea; the team voted. Result: predictive ordering to reduce restaurant food waste. *(Meeting 1)*

**Sep 27 – Oct 4 · Choosing the stack.** Candidates: React, Next.js, Angular for the frontend; FastAPI or Django, Node/Express, Spring, Laravel, Rails for the backend. Criteria: team familiarity, typing support, and how easily the backend can run Python forecasting libraries. Result: React (10 votes in the Discord poll), FastAPI (Python keeps forecasting and API in one language), PostgreSQL. See the comparison in [[Infrastructure and tools]]. *([#2](https://github.com/powr-soen-490/powr/issues/2))*

## October 2026

**Oct 4 · Splitting the work.** Formed Backend, POS & Integrations, and Documentation sub-teams. Lesson: tasks were assigned only two days before the end of Iteration 1, so most work merged at the deadline. We moved to sprint planning on the project board. *(Meeting 2)*

**Oct 11 · Database connections hanging.** A stuck database made requests hang. Added a 5-second connection timeout so the API fails fast. *([f71d208](https://github.com/powr-soen-490/powr/commit/f71d208))*

**Oct 13 · First stakeholder meeting.** Key finding: John prefers to under-order rather than over-order, because ordering is driven by uncertainty (weather, trends, catering). This made under-ordering a High risk ([[Risks]] #9). He also asked for a vendor marketplace, which became U-S #9. Toast API credentials were still pending on his side. *(Meetings 3 and 4)*

**Oct 7 – 20 · Password hashing.** Chose Argon2id, the algorithm OWASP recommends first for password storage. Trade-off: it is deliberately slow, which only affects sign-up and login (see [[Performance]]). Unknown emails are checked against a dummy hash so response time doesn't reveal which emails have accounts. *([PR #130](https://github.com/powr-soen-490/powr/pull/130))*

**Oct 26 · Storing POS secrets.** Toast's client secret and tokens are encrypted at rest with AES-256-GCM, with the key only in the environment. *([c30a6bc](https://github.com/powr-soen-490/powr/commit/c30a6bc), [#48](https://github.com/powr-soen-490/powr/issues/48))*

**Oct 28 · Choosing hosting.** Compared Render, Railway, Fly.io and Vercel for compute, and Neon vs. Supabase for PostgreSQL, on free-tier limits and idle behaviour. Result: Vercel (frontend), Render (API), Neon (database). Supabase was ruled out because it pauses after 7 days of inactivity and needs a manual restore. See [[Deployment Plan and Infrastructure]]. *([PR #141](https://github.com/powr-soen-490/powr/pull/141))*

## November 2026

**Nov 1 · Testing Toast without Toast.** Problem: CI can't call Toast (rate limits, partner access, credentials). Experiment: a fake Toast server plus recorded, scrubbed responses. Result: pagination, retries and token handling are tested on every PR with no real Toast calls; a test fails the run if a real Toast request is made. *([834702a](https://github.com/powr-soen-490/powr/commit/834702a), [PR #153](https://github.com/powr-soen-490/powr/pull/153))*

**Nov 1 · Fetching orders in windows.** First version fetched orders in weekly windows with paging so no single request is too large. *([6a50165](https://github.com/powr-soen-490/powr/commit/6a50165))*

**Nov (PR #147 review) · Voided orders.** A reviewer found that voided orders were being dropped entirely and that the Toast HTTP client was never closed. Fixed both: voided lines are kept and flagged, and the client is closed after each run. *([PR #147](https://github.com/powr-soen-490/powr/pull/147), [a8de4e8](https://github.com/powr-soen-490/powr/commit/a8de4e8))*

**Nov (PR #159 review) · Voided orders counted as revenue.** Reviewers caught voided orders being counted in the sales summary, and tests that never reached the validation they claimed to test. Both fixed before merge. *([PR #159](https://github.com/powr-soen-490/powr/pull/159))*

**Nov 16 · Restaurant GUID.** Entering the Toast restaurant GUID was in U-S #3's acceptance criteria but was missed on the Integrations page. Instead of asking the owner to type it, powr now looks it up from Toast. Lesson: check the acceptance criteria one by one before closing a task. *([#160](https://github.com/powr-soen-490/powr/issues/160), [PR #167](https://github.com/powr-soen-490/powr/pull/167))*

**Nov 16 · Business days, not calendar days.** A 1 a.m. sale belongs to the previous night's service. Changed the import to fetch one business day at a time and store `business_date`, and saved a bookmark after each day so a failed import resumes where it stopped. A unique key on (restaurant, provider, order ID) prevents duplicates on a re-run. *([046225c](https://github.com/powr-soen-490/powr/commit/046225c), [PR #171](https://github.com/powr-soen-490/powr/pull/171))*

**Nov 17 · Toast login limits.** Toast recommends at most 2 logins per hour. Logging in on every request would break that. Result: powr saves the access token and only logs in again when it expires; when Toast rejects the login, the connection is flagged "Needs reconnect". *([PR #179](https://github.com/powr-soen-490/powr/pull/179), `docs/integrations/toast.md`)*

**Nov 17 · PII in imported data.** A test claimed to check that no customer data is stored, but it skipped the mapper it was meant to test. Caught in review and fixed, so the test now goes through the real allow-list mapper. *([PR #177](https://github.com/powr-soen-490/powr/pull/177))*

**Nov 17 · Stakeholder sign-off.** John approved U-S #1–#5. New requests: compare each recommended order with the previous one (price change in %), price-drop notifications, and sub-recipes for homemade items such as feta and tzatziki. Fed into Release 2 planning. *(Meeting 7)*

**Nov (Release 1 feedback) · Shared POS credentials.** The grader found that `pos_credentials` has no `restaurant_id`, so any owner could read or replace the shared Toast login. The reviewer on [PR #144](https://github.com/powr-soen-490/powr/pull/144) had requested this change and it wasn't made. Planned fix: add `restaurant_id`, filter every query by it, and add a tenant isolation test. Lesson: don't approve a PR while its requested changes are unanswered.

**Nov 30 · Vendor marketplace data sources.** Evaluated USDA MARS API, USDA Local Food Directories, broadline distributor portals (Sysco), ordering platforms (Choco, Cut+Dry, BlueCart), and Places discovery for Mykonos Grill. **Result:** Release 2 will build on curated local Florida vendor data plus CSV/manual vendor catalogs (`vendor_items` normalized to base units), using USDA MARS only as an optional produce reference benchmark; live distributor APIs are deferred post-capstone. See [Vendor Marketplace: Data and Partners](Vendor-Marketplace:-Data-and-Partners). (#185)