### 1. Git Workflow & Branching
* **Default branch:** Protected `master` branch. All changes require an approved Pull Request that passes CI. Six commits in Release 1 still landed directly on `master` through an admin bypass; don't do this, even for small fixes.
* **Branch naming:** `<issue-number>-<short-description>`, created from the issue with GitHub's *Create a branch* button so every branch maps to exactly one issue.
  * Examples: `105-toastadapter-orders-menus-stock`, `140-dependency-scanner`, `149-bug-user-state-is-not-perssisted`
  * Some earlier branches use the `<type>/<issue-number>-<short-description>` form (e.g. `feat/21-hifi-mockups`).
* **Pull request titles:** `[#<issue-number>] <description>`, e.g. `[#105] ToastAdapter: orders, menus and stock`. The `[LLL]` prefix marks Life-Long Learning work: a spike in which a team member learns a technology the course didn't cover, required by the CEAB Life-Long Learning attribute. LLL issues are titled `[LLL] [Architecture: <subsystem>] Spike - <technical unknown>` (agreed in Meeting 5).
* **Issue titles:** user-story tasks start with `[U-S #<story>]`, bugs with `[BUG]`. Templates for PRs, user stories and bugs live in `.github/` ([0f55517](https://github.com/powr-soen-490/powr/commit/0f55517)).
* **Commit messages:** [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format, `<type>(<scope>): <description>`, enforced by commitlint ([#135](https://github.com/powr-soen-490/powr/issues/135), [PR #151](https://github.com/powr-soen-490/powr/pull/151)). Types in use: `feat`, `fix`, `docs`, `test`, `chore`, `build`, `ci`, `style`. Release Please reads these to generate the CHANGELOG and version bumps.

***

### 2. Language & Code Conventions
The stack selected in [Issue #2](https://github.com/powr-soen-490/powr/issues/2) is **React + TypeScript (Vite)** for the frontend, **Python 3.12 / FastAPI** for the backend, and **PostgreSQL**.

* **Python (backend):** [PEP 8](https://peps.python.org/pep-0008/), enforced in CI by **Ruff** (lint and format) and type-checked with **mypy**, with complexity limits configured ([19c0468](https://github.com/powr-soen-490/powr/commit/19c0468)).
* **TypeScript / React (frontend):** ESLint with the recommended rule sets from `@eslint/js`, `typescript-eslint`, `eslint-plugin-react-hooks` and `eslint-plugin-react-refresh` (`frontend/eslint.config.js`), plus the TypeScript compiler, enforced by the lint step in CI. ESLint also caps cyclomatic complexity at 15 (the same as the backend) and functions at 150 lines outside tests ([#213](https://github.com/powr-soen-490/powr/issues/213), [PR #256](https://github.com/powr-soen-490/powr/pull/256)). **Prettier** formats the frontend (100-character lines, no semicolons, single quotes, trailing commas); `npm run format` fixes formatting and CI fails if `npm run format:check` doesn't pass. The [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) is a reading reference only; its ESLint preset is not installed.
* **Source-file headers:** every source file starts with the AI declaration header defined in `AGENTS.md`. A check script runs in CI and fails the build if a header is missing ([a7426c6](https://github.com/powr-soen-490/powr/commit/a7426c6), [PR #14](https://github.com/powr-soen-490/powr/pull/14)).

***

### 3. Naming Rules

| Element | Convention | Example |
|---|---|---|
| Python modules, functions, variables | `snake_case` | `fetch_stock_items` |
| Python classes | `PascalCase` | `ToastAdapter`, `StockItem`, `MenuItem` |
| React components | `PascalCase` | `Button`, `AlertBanner` |
| TypeScript variables and functions | `camelCase` | `restoreSession` |
| Constants and environment variables | `UPPER_SNAKE_CASE` | `DATABASE_URL`, `ENVIRONMENT` |
| Database tables | `snake_case`, plural | `users`, `memberships`, `invites` |
| Python test files | `test_<module>.py` | `test_auth.py` |
