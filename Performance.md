### Status: Measured locally (Dec 2); staging measurements still to take
The code protects the three areas we care about (below). On Dec 2, 2026 we measured the API and a full import on a local copy of `master` (commit [`8bd5149`](https://github.com/powr-soen-490/powr/commit/8bd5149)) with the recorded Toast week, and we ran the first forecasting experiment on Mykonos Grill's real sales ([#51](https://github.com/powr-soen-490/powr/issues/51)). Staging could not be measured from our test environment, so Lighthouse and the real 30-day Toast pull are the next measurements.

### What We Measure

| Area | Target | How the code addresses it | Measured |
|---|---|---|---|
| **API response time** | Pages load their data in under 300 ms (excluding the free tier's wake-up after idling) | Indexed queries filtered by `restaurant_id`; sales are read from our database, not from Toast, on every page load | Locally: `/health` 2.4 ms, `/api/auth/me` 2.5 ms, 30-day sales summary 21 ms (median of 20; 32 ms at the 95th percentile) |
| **Sign-up and login** | Under 500 ms | Argon2id is slow on purpose (see trade-off below) | Locally: sign-up 73 ms, login 62 ms (median of 5) |
| **POS sync time** | A 30-day Toast pull completes in the background without timeouts | One business day per request with paging, a saved bookmark after each day, backoff when Toast throttles ([PR #171](https://github.com/powr-soen-490/powr/pull/171), [PR #153](https://github.com/powr-soen-490/powr/pull/153)); the HTTP client is closed after each run ([a8de4e8](https://github.com/powr-soen-490/powr/commit/a8de4e8)); database connections time out after 5 seconds ([f71d208](https://github.com/powr-soen-490/powr/commit/f71d208)) | Locally, recorded week: 7 days, 367 orders, 743 sale lines imported in **0.26 s**. This excludes Toast's network time, so the real 30-day pull on staging is still to measure |
| **Kitchen dashboard** | Lighthouse performance score of at least 80 on a tablet profile | Dashboard v2 ([PR #206](https://github.com/powr-soen-490/powr/pull/206)); the session is restored from the cookie on page load ([PR #150](https://github.com/powr-soen-490/powr/pull/150)) | To measure on staging ([#180](https://github.com/powr-soen-490/powr/issues/180)) |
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
* **Import:** start an import from Settings → Import and read the time between the start and the "done" status in the import job.
* **Dashboard:** Lighthouse in Chrome DevTools, tablet profile with mobile throttling ([#180](https://github.com/powr-soen-490/powr/issues/180)).
* **Forecast:** `python ml/baselines.py ml/data/daily-sales.csv` (README, "Forecasting data and baselines"); XGBoost will be scored with the same script.
* **Budget check:** the measured load stays within the free-tier limits of Vercel, Render and Neon ([[Budget]]).
