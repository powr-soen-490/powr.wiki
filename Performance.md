### Status: Local measurements recorded; Release 2 staging baseline pending
The API and recorded-data import have local measurements, but these do not establish staging performance. The Release 2 targets for a real 30-day Toast import and authenticated dashboard load below are proposals pending approval. No staging baseline has been recorded for either scenario.

### What We Measure

| Area | Target | How the code addresses it | Measured |
|---|---|---|---|
| **API response time** | Pages load their data in under 300 ms (excluding the free tier's wake-up after idling) | Indexed queries filtered by `restaurant_id`; sales are read from our database, not from Toast, on every page load | Locally: `/health` 2.4 ms, `/api/auth/me` 2.5 ms, 30-day sales summary 21 ms (median of 20; 32 ms at the 95th percentile) |
| **Sign-up and login** | Under 500 ms | Argon2id is slow on purpose (see trade-off below) | Locally: sign-up 73 ms, login 62 ms (median of 5) |
| **POS sync time** | Proposed: a 30-day Toast import p95 of 120 seconds or less across 10 runs; pending approval | One business day per request with paging, a saved bookmark after each day, backoff when Toast throttles ([PR #171](https://github.com/powr-soen-490/powr/pull/171), [PR #153](https://github.com/powr-soen-490/powr/pull/153)); the HTTP client is closed after each run ([a8de4e8](https://github.com/powr-soen-490/powr/commit/a8de4e8)); database connections time out after 5 seconds ([f71d208](https://github.com/powr-soen-490/powr/commit/f71d208)) | Staging p95 pending. The local recorded-week result excludes Toast network time and is not comparable to this target. |
| **Kitchen dashboard** | Proposed: authenticated dashboard p95 of 3 seconds or less across 10 warm runs; pending approval. Lighthouse score of at least 80 on a tablet remains a separate UX goal. | Dashboard v2 ([PR #206](https://github.com/powr-soen-490/powr/pull/206)); the session is restored from the cookie on page load ([PR #150](https://github.com/powr-soen-490/powr/pull/150)) | Staging p95 pending ([#180](https://github.com/powr-soen-490/powr/issues/180)). |
| **Forecast accuracy** | The XGBoost forecast beats the best baseline below | Backtest script with 12 weekly starting points and only earlier sales ([PR #200](https://github.com/powr-soen-490/powr/pull/200)) | Baselines on 10 dishes: seasonal naive **52.1%** WAPE, 28-day moving average **40.0%** WAPE ([[Forecasting: Data Exploration and Baselines]]) |
| **Forecast computation** | 14-day forecasts computed by a scheduled job, never while the manager waits | Planned: scheduled forecast job ([#202](https://github.com/powr-soen-490/powr/issues/202)) | Not built yet (Iteration 6) |

### The forecasting experiment (#51)
* **Question:** how accurate is a simple forecast on our stakeholder's real sales, so we know what XGBoost has to beat?
* **Design:** 10 dishes, Toast sales from April 2024 to November 2026, 12 weekly starting points, 14 days ahead, using only sales before each starting point. Two baselines: repeat last week (seasonal naive) and the 28-day average.
* **Result:** the moving average is better (40.0% WAPE vs 52.1%). A review found that one dish with flat sales made the MASE metric disappear for every dish; it was fixed before merging ([PR #200](https://github.com/powr-soen-490/powr/pull/200)).
* **Success criterion for U-S #7:** the XGBoost forecast must have a lower WAPE than the 28-day moving average (40.0%) on the same dishes and starting points, and its bias must stay close to zero or slightly positive, because running out costs more than a slight over-order ([[Risks]] #9).

### Known Trade-off
Passwords are hashed with Argon2id ([PR #130](https://github.com/powr-soen-490/powr/pull/130)), which is deliberately slow to resist brute-force attacks. It adds about 60–70 ms to sign-up and login only (measured above); no other endpoint is affected.

### Evaluation Method
* **API latency:** the script times each endpoint 20 times and reports the median and the 95th percentile. On staging: `curl -w "%{time_total}\n" -o /dev/null -s https://powr-backend-staging.onrender.com/health`, after one request to wake the free tier (the first request after idling can take about a minute).
* **Import and dashboard:** the opt-in [`staging-performance` workflow](https://github.com/powr-soen-490/powr/blob/master/.github/workflows/performance.yml) runs ten dashboard loads and ten imports over one 30-day window, reports p95 and import counts, and uploads a JSON artifact. It requires a dedicated synthetic-data staging restaurant with Toast connected and the `STAGING_PERF_EMAIL` and `STAGING_PERF_PASSWORD` environment secrets. It reports measurements only; the proposed limits are not enforced until approved.
* **Lighthouse:** Chrome DevTools, tablet profile with mobile throttling ([#180](https://github.com/powr-soen-490/powr/issues/180)).
* **Forecast:** `python ml/baselines.py ml/data/daily-sales.csv` (README, "Forecasting data and baselines"); XGBoost will be scored with the same script.
* **Budget check:** the measured load stays within the free-tier limits of Vercel, Render and Neon ([[Budget]]).
