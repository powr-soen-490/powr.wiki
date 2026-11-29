### Status: Active
Testing tooling and CI pipelines are set up and run on every pull request to `master`. They were built on the stack decided in [Issue #2](https://github.com/powr-soen-490/powr/issues/2) and the project structure from [Issue #8](https://github.com/powr-soen-490/powr/issues/8).

### 1. Testing Strategy
* **Frontend Unit Testing (Vitest):** Component and logic tests using Vitest, React Testing Library, and jsdom. Examples include form validation for the sign-up and login pages, the logout flow, the Toast connection page and the sales import page. Tests live next to the code they test in `frontend/src/` (`*.test.ts`, `*.test.tsx`), so the TypeScript check covers them too ([#198](https://github.com/powr-soen-490/powr/pull/198)).
* **Backend Unit Testing (pytest):** Fast tests with no database, covering core logic such as password hashing and policy rules, configuration, and the health endpoint. Tests live in `backend/tests/unit/`.
* **Backend Integration Testing (pytest):** Tests that run against a real PostgreSQL database, covering the authentication flow, authorization rules, the auth tables, and tenant isolation (one restaurant can never read another restaurant's data). Tests live in `backend/tests/integration/`.
* **End-to-End Testing (Playwright):** Full user flows in a Chromium browser: signing up, logging out (and checking the session is gone on the server), logging back in, and being redirected from protected pages. An end-to-end test for connecting Toast and running an import with recorded Toast data is planned. Playwright starts the frontend and a test backend automatically. Tests, their configuration and their own `package.json` live in `e2e/`.
* **POS Ingestion Testing (Mocks):** Because third-party POS APIs have rate limits and authentication restrictions, automated tests run against saved Toast responses rather than live API calls. CI never calls Toast directly.
* **UI/Manual Verification:** Kitchen workflows (reviewing recommended orders, updating stock counts) are also verified manually on preview deployments before merging.

### 2. Code Coverage
* **Tool:** Codecov, which combines frontend (Vitest) and backend (pytest) coverage reports.
* **Target:** At least **80%** coverage for the whole project and for the lines changed in each pull request.
* **Enforcement:** Codecov posts a report on every pull request, and both coverage checks must pass before merging.

### 3. Continuous Integration Pipeline (GitHub Actions)
| Workflow | Runs on | What it does |
|---|---|---|
| **ci** | Every pull request and push to `master` | **lint:** ESLint and TypeScript type check (frontend), Ruff lint and format check and mypy (backend), and the Source-File AI Declaration check · **frontend-tests:** Vitest with coverage · **backend-tests:** pytest unit and integration tests with a PostgreSQL service and coverage |
| **Playwright Tests** | Every pull request and push to `master` | Runs the end-to-end test suite in Chromium and uploads the Playwright report |
| **deploy-staging** | After `ci` passes on `master` | Verifies the staging deployment with smoke tests on the backend `/health` endpoint and the frontend, then records the deployment in the GitHub Release (see [[Deployment Plan and Infrastructure]]) |
| **release** | Every push to `master` | Release Please prepares versioned releases and the CHANGELOG from Conventional Commit messages |
| **Discord PR Notification** | Every pull request | Posts the pull request and its reviewers in the team Discord |

### 4. Merge Requirements
A pull request can only be merged into `master` once:
* At least **one** team member has approved it.
* The required checks pass: `lint`, `frontend-tests`, `backend-tests`, `codecov/patch`, and `codecov/project`.
* The branch is up to date with `master`.

### 5. Running the Tests Locally
| Suite | Where | Command |
|---|---|---|
| Frontend unit tests | `frontend/` | `npm test` (with coverage: `npm run test:coverage`) |
| Frontend lint and type check | `frontend/` | `npm run lint` and `npx tsc -b` |
| Backend unit tests | `backend/` | `pytest tests/unit` |
| Backend integration tests | `backend/` (PostgreSQL running) | `pytest tests/integration` |
| Backend lint and type check | `backend/` | `ruff check .`, `ruff format --check .`, `mypy` |
| End-to-end tests | `e2e/` | `npm ci`, `npx playwright install --with-deps chromium`, `npm test` |
