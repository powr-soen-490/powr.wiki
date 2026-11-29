### 1. Project Management & Collaboration
* **Source Control:** GitHub (Git workflow with branch protection on `master`)
* **Project Tracking:** GitHub Projects (Kanban board synced to milestones and user stories)
* **Documentation & Wiki:** GitHub Wiki (architecture, [[Iterations and Releases]], [[Engineering Notebook]] for decisions)
* **Team Communication:** Discord (Asynchronous announcements, team polling, and task coordination)
* **UI Design & Prototyping:** Figma for the design foundations and component library; hi-fi screens built as clickable React pages (see [[UX and Mockups]])

### 2. Core Application Stack (Finalized)
Following a team-wide Discord poll, the core stack was finalized in [Issue #2 - Spike: Tech Stack Evaluation & Framework Selection](https://github.com/powr-soen-490/powr/issues/2):
* **Frontend:** React (TypeScript)
* **Backend:** Python (FastAPI), chosen for its native async performance, typing support, and seamless integration with ML/forecasting libraries
* **Database:** PostgreSQL, a relational schema to handle POS orders, recipes/BOM, and inventory mappings

#### How we chose: alternatives considered
Criteria, from Issue #2: (1) team familiarity across 11 contributors, (2) static typing, (3) running Python forecasting libraries (pandas, scikit-learn, XGBoost) without a second language, (4) handling POS OAuth callbacks and background jobs, (5) free hosting.

| Layer | Options considered | Chosen | Why | Why not the others |
|---|---|---|---|---|
| Frontend | React, Next.js, Angular | **React + TypeScript (Vite)** | Most of the team already knew React (10 votes in the team poll); TypeScript catches API contract mistakes; Vite builds a static site that Vercel hosts for free | Next.js adds server rendering we don't need for a logged-in dashboard; Angular had little team experience and a steeper learning curve |
| Backend | FastAPI, Django, Node.js/Express, Java/Spring, PHP/Laravel, Ruby on Rails | **Python + FastAPI** | Forecasting must be in Python, so one language for API and ML; type hints with Pydantic validation; async support for slow POS calls | Django brings an ORM, admin and templates we don't use; Node, Spring, Laravel and Rails would force a second language next to the Python forecasting code |
| Database | PostgreSQL (others not formally compared) | **PostgreSQL** | Relational data (orders, lines, recipes, ingredients, vendors) with constraints that protect it, e.g. a sale line can only belong to an order of the same restaurant; `NUMERIC` for money; free hosting on Neon | A document store would push those integrity rules into application code |
| Hosting | Render, Railway, Fly.io, Vercel; Neon vs. Supabase | **Vercel + Render + Neon** | Lasting free tiers that fit a FastAPI container and PostgreSQL | Full comparison in [[Deployment Plan and Infrastructure]] |

Decision record: Issue #2 ([poll result comment](https://github.com/powr-soen-490/powr/issues/2#issuecomment-5985013827)) and the [[Engineering Notebook]].

### 3. Data & POS Integration Services
* **Primary POS Ingestion:** Toast POS Developer API (Sandbox & Stakeholder Merchant Instance)
* **Secondary POS Targets:** Square (planned pilot option, [U-S #31](https://github.com/powr-soen-490/powr/issues/45)); Clover not started
* **API Exploration & Testing:** Postman (exploring Toast API endpoints, testing authentication, and saving example responses used as test fixtures)
* **Database (Relational):** PostgreSQL on Neon Serverless free tier (chosen over Supabase, see [[Deployment Plan and Infrastructure]])
* **Forecasting Environment (Release 2):** Python (pandas, scikit-learn, XGBoost), trained on a schedule with GitHub Actions ([#164](https://github.com/powr-soen-490/powr/issues/164))
* **Feature flags:** Flagsmith, to turn features on per environment without a deploy ([PR #145](https://github.com/powr-soen-490/powr/pull/145))
* **Local database admin:** pgAdmin in Docker Compose ([PR #170](https://github.com/powr-soen-490/powr/pull/170))

### 4. Quality Assurance & CI/CD
* **Continuous Integration:** GitHub Actions pipelines for linting, type checking, and automated tests on every pull request to `master`
* **Frontend Unit Testing:** Vitest with React Testing Library
* **Backend Testing:** pytest (unit tests and integration tests against PostgreSQL)
* **End-to-End Testing:** Playwright (full user flows in a real browser, e.g. sign-up and login)
* **Code Coverage:** Codecov, with an 80% coverage target enforced on pull requests
* **Static analysis:** Ruff and mypy (strict) for the backend; ESLint (`@eslint/js`, `typescript-eslint`, React Hooks rules) and the TypeScript compiler for the frontend
* **Dependency scanning:** `pip-audit` and `npm audit` on every pull request and daily ([PR #146](https://github.com/powr-soen-490/powr/pull/146))
* See the full specification on the [[Testing Plan and Continuous Integration]] page.
