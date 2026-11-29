### Status: Staging deployed (Release 1)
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

**Rollout note (updated November 27, 2026):** The automated `master` deployment and verification flow has been active since [PR #141](https://github.com/powr-soen-490/powr/pull/141) was merged on October 28, 2026. Of the 21 `deploy-staging` runs so far, 16 passed, including the final Release 1 commit. The 5 failures ([run 9](https://github.com/powr-soen-490/powr/actions/runs/42938005699), [10](https://github.com/powr-soen-490/powr/actions/runs/42951875542), [11](https://github.com/powr-soen-490/powr/actions/runs/43802083934), [18](https://github.com/powr-soen-490/powr/actions/runs/44124265632), [21](https://github.com/powr-soen-490/powr/actions/runs/44446013783)) all ran about 10 minutes, the length of the "Wait for the backend to serve this commit" step: Render did not serve the new commit in time. None of the 5 changed backend code, and the next merge deployed normally each time. Cause still to investigate: Render may skip or delay a rebuild when the backend didn't change.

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

The `Release1` tag points to an earlier commit (Nov 13); the record above is the version that was demoed and signed off. From Release 2 on, tag each release `v*` on its final commit so the workflow writes this record into the GitHub Release automatically.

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

## Acknowledgment
This page was drafted with assistance from Claude to summarise free-tier limits.