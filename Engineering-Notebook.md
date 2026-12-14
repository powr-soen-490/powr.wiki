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

**Nov 18 · Release 2 planning.** After the Release 1 retrospective ("at most 2 user stories per iteration"), we wrote the Release 2 issues (#183–#194) and spread them over Iterations 6 to 8, following the chain recipes → forecast → ingredient usage → recommended orders. Iteration 5 was kept for the Release 1 feedback and the design spike. *(#183–#194)*

**Nov 19 · Dashboard v2 design.** The frontend team reviewed the Canva mockups and the brand proposal. What was then built in Dashboard v2 (PR #206): our own colours, fonts and logo, Phosphor icons instead of the default Lucide set (a big reason the app looked "AI-made"), no big food photos, and no stock anywhere. *([#190](https://github.com/powr-soen-490/powr/issues/190), [[Brand Identity]], Meeting 8)*

**Nov 29 · Rate limit on public invite links.** A review of the invite flow pointed out that the public accept endpoint could be used to guess links. Even though a link is 32 random bytes, we added a limit (10 invalid links per client IP in 15 minutes) and a check that the accepted EULA version is the current one. *([PR #166](https://github.com/powr-soen-490/powr/pull/166))*

**Nov 29 · Forecast metric hidden by one flat dish.** Reviewing the forecasting baselines, we found that one dish with flat sales in its training window set MASE to `null` for every dish, which would have hidden the metric on real data. Fixed: those dish/start combinations are skipped and counted; multi-dish tests added. Lesson: test with more than one item. *([PR #200](https://github.com/powr-soen-490/powr/pull/200))*

**Nov 30 · Stakeholder drops multi-user accounts.** John told us he is the only person who will use powr at his restaurant. We closed U-S #2 (invite a kitchen manager) and its tasks as not planned, although its backend was already merged. Lesson: confirm a story with the stakeholder before building it. *(#114, #42, #115, #116)*

**Nov 30 · Wrong error on sign-up.** Moving the sign-up SQL into `modules/auth`, every database error was turned into "account exists" (409), hiding real failures. A review caught it; now only a taken email gives 409, and the case of two sign-ups with the same email at the same time was tested on a real database. *([PR #201](https://github.com/powr-soen-490/powr/pull/201))*

## December 2026

**Dec 1 · Vendors and pack sizes.** Vendor pack descriptions ("Case of 6 x 1 kg") are converted to the ingredient's base unit (g, mL or each) when they are entered or imported from CSV, instead of being parsed at run time. A CSV import reports each bad row instead of failing the whole file. *([PR #203](https://github.com/powr-soen-490/powr/pull/203), [#185](https://github.com/powr-soen-490/powr/issues/185))*

**Dec 1 · Versioned recipes.** A recipe change creates a new version with an effective date, so past sales keep the recipe that was used at the time and ingredient usage can be recomputed correctly. Ingredients are archived, never deleted, so old versions keep pointing at them. *([PR #181](https://github.com/powr-soen-490/powr/pull/181))*

**Dec 1 · Contrast tested, not eyeballed.** For the dark theme, a test checks 32 text/background colour pairs against the WCAG AA ratio (4.5:1) in both themes, so a later colour change can't silently break readability. *([PR #206](https://github.com/powr-soen-490/powr/pull/206))*

**Dec 1 · Iteration 6 planning.** The team estimated every Iteration 6 task with story points, priority and risk before starting it, which the Release 1 grading found missing. *(Sprint planning, Dec 1)*

**Dec 6 · Accounts before restaurants.** For onboarding, an account can now exist without a restaurant and own several, and each restaurant has its own POS connection. A session's current restaurant is checked against the database on every request, so endpoints on restaurant data answer 403 until one is picked. *([PR #246](https://github.com/powr-soen-490/powr/pull/246), [#205](https://github.com/powr-soen-490/powr/issues/205))*

**Dec 7 · An email never breaks a request.** `send_email` returns true or false and logs a failure without the recipient, content or key, so a provider outage can't fail a sign-up, an invite or a password reset. Templates live in the repository, and a missing value is an error instead of a blank in the email. *([PR #250](https://github.com/powr-soen-490/powr/pull/250))*

**Dec 8 · One forecast model per dish.** Each dish gets its own XGBoost model with P10/P50/P90 forecasts. A single dish sees a holiday too rarely to learn its effect, so each holiday (Thanksgiving, Christmas Eve, ...) gets one restaurant-wide effect learned from earlier years, and that day's dish forecasts are multiplied by it. Dishes with less than 8 weeks of history use a same-weekday average and are flagged as low confidence. A 12-week rolling backtest compares the model against seasonal naive. *([PR #247](https://github.com/powr-soen-490/powr/pull/247), [#183](https://github.com/powr-soen-490/powr/issues/183))*

**Dec 8 · Security state survives a restart.** Failed logins and logged-out sessions were kept in memory, so a restart or a second worker forgot them. They are now in PostgreSQL (only a hash of each revoked token), and the backend trusts forwarded IP headers only from known proxies. *([PR #243](https://github.com/powr-soen-490/powr/pull/243), [#211](https://github.com/powr-soen-490/powr/issues/211))*

**Dec 9 · A password reset ends every session.** Reset links are single-use, expire after an hour and are stored hashed. Asking for one gives the same answer whether or not the email has an account. A successful reset logs the account out everywhere. *([PR #252](https://github.com/powr-soen-490/powr/pull/252), [#216](https://github.com/powr-soen-490/powr/issues/216))*

**Dec 9 · A bug that got through review.** After Dashboard v3, a brand-new account skipped the setup flow because the flow assumed every owner already had a restaurant. It was found by testing sign-up by hand and fixed the next day: adding the restaurant is now the first step. Lesson: test the flows with a brand-new account, not only with seeded data. *([PR #254](https://github.com/powr-soen-490/powr/pull/254), [#253](https://github.com/powr-soen-490/powr/issues/253))*

**Dec 13 · The powr team approves everyone who joins.** Platform admins are set by a script, never in the app, and admin endpoints answer 404 to everyone else so they don't reveal that they exist. Owners get a one-time link valid 7 days, and kitchen managers 72 hours, only after approval. *([PR #257](https://github.com/powr-soen-490/powr/pull/257), [#220](https://github.com/powr-soen-490/powr/issues/220))*

**Dec 14 · Merging many PRs at once.** 8 PRs were merged on Dec 8–9, and the branches still open needed several rounds of merge conflict fixes. Lesson: merge master into open branches every day during busy weeks. *(Iteration 6 retrospective)*

