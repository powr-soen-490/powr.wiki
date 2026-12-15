### Status: Staging deployed (Release 1); Iteration 6 deployed Dec 14 (see the [Iteration 6 deployment record](#iteration-6-deployment-record-release-2))
Hosting targets were selected under [Issue #5](https://github.com/powr-soen-490/powr/issues/5). Staging deployment and continuous delivery were completed in [Issue #100](https://github.com/powr-soen-490/powr/issues/100) ([PR #141](https://github.com/powr-soen-490/powr/pull/141), merged October 28, 2026).

### Baseline Requirements
* **Zero-Cost Operation:** Leverage reliable free-tier cloud platforms (e.g., Vercel/Netlify for web client, Render/Railway for backend, Supabase/Neon for PostgreSQL) matching the project budget.
* **Containerized Workflows:** Standardized Docker configurations for uniform local development and staging environments.
* **Automated CI/CD:** Automated builds and pull request preview deployments managed via GitHub Actions.

### Tracking
* Hosting selection: **Issue #5: Spike: Cloud Hosting Evaluation & CI/CD Deployment Pipeline** (closed).
* Staging deployment and continuous delivery: **Issue #100** (closed).

## 1. Context

| Item | Decision |
|---|---|
| Frontend | React (TypeScript) |
| Backend | Python, FastAPI |
| Database | PostgreSQL (POS orders, recipes/BOM, inventory mappings) |
| Budget | $0 for hosting (free tiers); see [[Budget]] |
| Team size | 11 contributors |
| Special needs | POS OAuth callbacks (Square, Toast, Clover, Cluster), scheduled forecasting jobs |

## 2. Decision summary

| Layer | Choice | Why |
|---|---|---|
| React frontend | Vercel Hobby (or Render static site) | Free, PR previews, static build needs no server |
| FastAPI backend | Render free web service | Only candidate with a lasting free long-running container |
| Postgres | Neon Free | Built-in pooler, gentle idle behaviour, free branches for staging |
| Scheduled/batch forecasting | GitHub Actions scheduled workflow | Render free has no background workers; Actions is free on public repos |
| CI | GitHub Actions | Already in the repo |

## 3. Host comparison (compute and memory)

| Host | Free offering  | Idle behaviour | Fit for FastAPI | Verdict |
|---|---|---|---|---|
| **Render** (web service) | Lasting free tier; 750 instance hours/month shared across the workspace  | Spins down after 15 min idle; ~1 min wake | Yes (single worker) | **Use for API** |
| **Render** (worker/cron) | Not on free (starts at Starter, $7)  | n/a | No | Use GitHub Actions instead |
| **Railway** | One-time $5 trial (30 days), then Free plan with $1/month credit | No sleep, but credit runs out | Short-lived | Not sustainable at $0 |
| **Fly.io** | No lasting free tier for new customers; trial of 2 VM-hours or 7 days  | n/a | No | Ruled out |
| **Vercel Hobby** | Lasting free tier, non-commercial use only  | Serverless, no persistent process | Poor for batch/forecasting | **Use for frontend only** |


## 4. PostgreSQL comparison (Neon vs Supabase)

| Item | Neon Free | Supabase Free |
|---|---|---|
| Storage | 0.5 GB per project | 500 MB per project |
| Idle behaviour | Suspends after 5 min idle; resumes on next connection | **Pauses after 7 days inactivity; manual restore** |
| Direct connections | ~104 at 0.25 CU (7 reserved) | 60 |
| Pooler | PgBouncer, transaction mode, up to 10,000 client connections, on every plan | Pooler with 200 client connections |
| How to use the pooler | Add `-pooler` to the endpoint hostname | Use the pooler connection string |
| Backups | Short free restore window | None on Free |
| Branching | 10 branches per project | No |
| Main risk | Burning CU-hours with frequent wake-ups | Pause during quiet weeks or before a demo |

## 5. Deployment workflow
### The GitHub Branching Strategy
* `master` is the main branch which represents the stable and running application. 
*  Always use GitHub’s "Create a branch" feature -> Inside the GitHub Issue sidebar, developers should click "Create a branch" under the Development section. This automatically names the branch after the issue (e.g., 12-fix-login-bug) and links them together.
* Before opening or merging a Pull Request, update your branch with the latest changes and resolve conflicts.
* Link the PR to its issue with a closing keyword, such as Closes #12.

### The Pull Request & CI Pipeline
* GitHub Actions runs linting and tests on every PR.
* Require all checks to pass and at least one teammate’s approval before merging.

## 6. Environment variable strategy
Principles:
1. Add .env to your .gitignore immediately to prevent anyone from accidentally pushing real secrets to GitHub.
2. Never commit .env. Commit .env.example with placeholder values instead.
3. Commit `.env.example` with every variable name and a safe placeholder.
4. Least privilege: only DevOps leads get host dashboard access to production secrets.
5. If a secret is leaked or pasted somewhere it shouldn't be, rotate it.
6. Store application secrets in the hosting provider's environment settings. GitHub Actions may use non-secret repository variables for public staging URLs; never put application credentials in the workflow or repository.


## 7. References
- Render free tier docs: https://render.com/docs/free
- Vercel limits: https://vercel.com/docs/limits
- Neon plans: https://neon.com/docs/introduction/plans
- Neon connection pooling: https://neon.com/docs/connect/connection-pooling
- Supabase pricing: https://supabase.com/pricing
- Railway pricing: https://docs.railway.com/reference/pricing
- Fly.io pricing: https://fly.io/docs/about/pricing/

## 8. Staging deployment architecture

The staging stack uses Vercel for the React frontend, Render for the FastAPI backend, and Neon for PostgreSQL.

```mermaid
flowchart LR
    Dev[Developer] -->|PR merged to master| GH[GitHub]
    GH --> CI{CI passes?}
    CI -->|checks pass| Render[Render: FastAPI Docker service]
    GH -->|Git integration| Vercel[Vercel: React and Vite]
    Render -->|migrations on service start| Neon[(Neon PostgreSQL)]
    Browser[User browser] --> Vercel
    Vercel -->|/api/* rewrite| Render
    CI -->|success| Verify[Staging verification workflow]
    Verify -->|GET /health: status, database, commit| Render
    Verify -->|GET /| Vercel
    Verify -->|deployment outcome| Record[GitHub environment and release record]
```

### Staging endpoints

| Component | Host | Staging endpoint |
|---|---|---|
| Frontend | Vercel | https://powr-rho.vercel.app |
| Backend | Render, Ohio | https://powr-backend-staging.onrender.com |
| Database | Neon, AWS US East 2 (Ohio) | Private; connection string is configured only in Render |

Render's free service may sleep when idle, so the first request can take about a minute to wake.

### Deployment flow

1. A pull request is merged into `master` after required CI checks pass.
2. Render builds and deploys the backend after CI checks pass. On container start, the app applies database migrations and then starts the API.
3. Vercel deploys the frontend from the connected Git repository. Its `/api/*` rewrite sends API requests to Render.
4. The staging verification workflow waits for `/health` to report the deployed commit, checks that the API and database are healthy, and checks that the frontend responds.
5. The GitHub `staging` environment records the workflow deployment. For a tagged release, the workflow adds the deployment version, commit, environment, UTC date, outcome, and run link to the corresponding GitHub Release.

**Rollout note (updated December 3, 2026):** Staging deployments succeeded on November 16 ([run 43971161480](https://github.com/powr-soen-490/powr/actions/runs/43971161480), commit `24404ce705cf62b8a066f80a7a8faa5ad4df22b7`) and November 17 ([run 44181955114](https://github.com/powr-soen-490/powr/actions/runs/44181955114), commit `1cd5806ece76cad0ed5e467deb2b34bf1999fb91`), including the final Release 1 deployment.

### Release 1 deployment record

| Field | Value |
|---|---|
| Version | Release 1 (final commit of Iteration 4) |
| Commit | [`1cd5806`](https://github.com/powr-soen-490/powr/commit/1cd5806ece76cad0ed5e467deb2b34bf1999fb91): "[#173] Save and reuse the Toast token, and show Needs reconnect when Toast rejects the login (#179)" |
| Environment | Staging: frontend on Vercel (https://powr-rho.vercel.app), backend on Render (https://powr-backend-staging.onrender.com), database on Neon |
| Date (UTC) | 2026-11-17 21:38 |
| Outcome | Success: `/health` reported this commit with a healthy database, and the frontend responded |
| Verification run | [deploy-staging #20](https://github.com/powr-soen-490/powr/actions/runs/44181955114) |
| Stakeholder demo and sign-off | Nov 17, 2026 (Meeting 7 in [[Meeting Minutes]]) |

The `Release1` tag now points to the final November 17 commit recorded above. From Release 2 on, tag each release `v*` on its final commit so the workflow writes this record into the GitHub Release automatically.

### Iteration 6 deployment record (Release 2)

Every merge to `master` in Iteration 6 was deployed to staging and checked by the `deploy-staging` workflow: 14 of the 17 runs (#34 to #50) succeeded. Three failed at the step "Wait for the backend to serve this commit": the Dec 3 and Dec 4 runs for [PR #236](https://github.com/powr-soen-490/powr/pull/236) and [PR #237](https://github.com/powr-soen-490/powr/pull/237) ([#34](https://github.com/powr-soen-490/powr/actions/runs/47206985902), [#35](https://github.com/powr-soen-490/powr/actions/runs/47233463181)), and the Dec 9 run for [PR #255](https://github.com/powr-soen-490/powr/pull/255) ([#46](https://github.com/powr-soen-490/powr/actions/runs/48231306990)). The backend did not report the new commit in time; each time, the next deploy succeeded.

| Field | Value |
|---|---|
| Version | Iteration 6 (tag `Iteration6`, moved to the last commit of Dec 15) |
| Commit | [`47b1e67`](https://github.com/powr-soen-490/powr/commit/47b1e67): "[#172] [LLL] [Architecture: Recipe & Inventory Domain] Spike (#249)" ⟨update if more PRs merge before the tag⟩ |
| Environment | Staging: frontend on Vercel (https://powr-rho.vercel.app), backend on Render (https://powr-backend-staging.onrender.com), database on Neon |
| Date (UTC) | 2026-12-14 04:24 |
| Outcome | Success: `/health` reported this commit with a healthy database, and the frontend responded |
| Verification run | [deploy-staging #50](https://github.com/powr-soen-490/powr/actions/runs/49212110168) |
| Not deployed | The forecast worker (`powr-forecast-staging` in `infra/render.yaml`) needs a paid Render plan, so staging has no scheduled forecasts yet ([[Budget]]) |
| Stakeholder demo and sign-off | ⟨date and meeting, when it happens⟩ |

### Secrets and deployment configuration

Database credentials and the session signing key belong only in the hosting provider's environment settings. Do not put secret values in GitHub, the wiki, or the repository. GitHub Actions uses only the non-secret `STAGING_API_URL` and `STAGING_APP_URL` repository variables. Render's `CORS_ORIGINS` is configured as `["https://powr-rho.vercel.app"]`.

## 9. Release strategy

Releases use Conventional Commits and release-please to prepare versioned GitHub Releases and tags. GitHub Releases and their tags are retained as the durable record of each shipped version. Each deployed tagged release should include the exact commit, staging destination, deployment date, outcome, and the verification workflow run.

| Stage | Audience and environment | Promotion criteria |
|---|---|---|
| Stakeholder | Course stakeholders and product owner; staging | CI and staging smoke test pass; stakeholders review the demo and provide feedback. |
| Friends and family | A small group of trusted users; staging | No known critical issues; feedback is collected and triaged. |
| Alpha | A small, invited set of restaurant users; production only when approved | Stakeholder sign-off, operational checks and a rollback plan are ready; resolve data-loss or security issues before widening access. |
| Beta | A wider invite-only group of restaurants; production only when approved | Alpha feedback is addressed, core workflows are stable, and no open data-loss or critical security issues remain. |

Production promotion is a future step, not part of the current staging deployment. Do not use real restaurant or customer data in staging.

## 10. Forecast model lifecycle (#164)

How a retrained forecast model goes live, and how to go back. Details: `docs/development/model-lifecycle-spike.md` in the repository.

| Question | Decision |
|---|---|
| Model registry | A Postgres table, not MLflow. `forecast_runs` stores each run's settings, training window, backtest scores and status per restaurant; `live_forecast_runs` points each restaurant at the run its forecast pages show; `forecast_models` keeps the trained models. MLflow would need its own tracking server and artifact store, a new service to run and secure. |
| Which forecast goes live | A run with the live settings, and a restaurant's first run, always go live, so forecasts include the latest sales. If one doesn't beat "same as last week" in its backtest, the forecast pages show "Plan with extra margin". |
| Blocking a worse model | A run with changed settings is rejected if its error (WAPE) is worse than the live settings' on the same backtest weeks, or its P90 coverage is more than 5 points lower (orders size safety stock from P90). After a rejection, the scheduler retrains with the live settings, so the forecast never goes stale. |
| Rollback | `python scripts/forecast_rollback.py restore --restaurant <id> --run <run id>`. It forecasts again from that run's saved models, or retrains with its saved settings if they were deleted. No redeploy. A rollback lasts until the next scheduled run. |
| Model storage | XGBoost's own model format (not pickle), compressed, in Postgres. Kept for the live run and the one before it; about 116 MB for the stakeholder restaurant (214 menu items), roughly a quarter of Neon Free's 0.5 GB. Everything a run produces is in Postgres, so the lifecycle works on a long-running worker or on a runner that's thrown away after each run. |

### Where scheduled retraining runs: open decision

| | Render background worker | GitHub Actions scheduled workflow |
|---|---|---|
| Cost | Paid plan (Starter, $7/month); see [[Budget]] | Free on public repositories |
| Code | Ready (`infra/render.yaml`, `scheduler.py`) | Needs a workflow (daily `schedule` plus `workflow_dispatch`) and a run-once option for the scheduler |
| Database URL | Read from the backend service through a Blueprint reference; nothing in GitHub | A GitHub environment secret: an exception to section 6, principle 6 |
| Reliability | Checks every minute; catches up after a restart | Scheduled runs can start late under load, and pause after 60 days without repository activity |
| Rollback | From the worker's shell (the image includes `scripts/`) | A `workflow_dispatch` workflow sharing a `concurrency` group with the forecast workflow |

Until the team decides, forecast runs and rollbacks are started by hand from `backend/` with the database URL set, and staging has no scheduled forecasts.

## Acknowledgment
This page was drafted with assistance from Claude to summarise free-tier limits.
