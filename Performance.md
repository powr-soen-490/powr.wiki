### Status: Safeguards in code, benchmarks pending on staging
The stack is selected ([Issue #2](https://github.com/powr-soen-490/powr/issues/2)) and the first features are deployed to staging ([#100](https://github.com/powr-soen-490/powr/issues/100)). The code below already protects the three areas we care about; formal measurements are taken against the staging environment.

### What We Measure

| Area | Target | How the code addresses it | Measured |
|---|---|---|---|
| **Kitchen dashboard responsiveness** | Pages usable on a tablet over a mobile connection without sluggish rendering | Dashboard v1 exists as clickable hi-fi mockups ([#21](https://github.com/powr-soen-490/powr/issues/21), [PR #133](https://github.com/powr-soen-490/powr/pull/133)); session is restored from the cookie on page load so returning users skip the login round-trip ([PR #150](https://github.com/powr-soen-490/powr/pull/150)) | [Lighthouse score on staging] |
| **POS sync time** | A 30-day Toast pull completes in the background without timeouts | Orders are fetched in weekly windows with paging so no request is too large ([6a50165](https://github.com/powr-soen-490/powr/commit/6a50165), [PR #147](https://github.com/powr-soen-490/powr/pull/147)); rate-limit backoff slows the sync down instead of failing when Toast throttles ([PR #153](https://github.com/powr-soen-490/powr/pull/153)); the Toast HTTP client is closed after each run ([a8de4e8](https://github.com/powr-soen-490/powr/commit/a8de4e8)); database connections time out after 5 seconds so a stuck database fails fast ([f71d208](https://github.com/powr-soen-490/powr/commit/f71d208)) | [duration of 30-day pull] |
| **Forecasting computation** | 14-day ordering suggestions computed without the manager waiting on a spinner | Not implemented yet; planned for Release 2 | N/A |

### Known Trade-off
Passwords are hashed with Argon2id ([PR #130](https://github.com/powr-soen-490/powr/pull/130)), which is deliberately slow to resist brute-force attacks. This adds a small, fixed cost to sign-up and login only; no other endpoint is affected.

### Evaluation Method
* **Endpoint latency:** time requests to the staging API, starting with the health endpoint, e.g. `curl -w "%{time_total}\n" -o /dev/null -s <staging-api-url>/health`.
* **Dashboard:** Lighthouse and the Network tab in browser dev tools, with mobile throttling enabled.
* **POS sync:** time a 30-day Toast pull end to end.
* **Budget check:** confirm the measured load stays within the free-tier compute limits of our hosting (Vercel frontend, Render backend).
