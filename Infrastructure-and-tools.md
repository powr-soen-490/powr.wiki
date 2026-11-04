### 1. Project Management & Collaboration
* **Source Control:** GitHub (Git workflow with branch protection on `master`)
* **Project Tracking:** GitHub Projects (Kanban board synced to milestones and user stories)
* **Documentation & Wiki:** GitHub Wiki (Sprint reviews, architecture, ADRs)
* **Team Communication:** Discord (Asynchronous announcements, team polling, and task coordination)
* **UI Design & Prototyping:** Figma (design foundations, component library, and hi-fi screens for dashboard v1)

### 2. Core Application Stack (Finalized)
Following a team-wide Discord poll, the core stack was finalized in [Issue #2 - Spike: Tech Stack Evaluation & Framework Selection](https://github.com/gabrielshufelt/powr/issues/2):
* **Frontend:** React (TypeScript)
* **Backend:** Python (FastAPI), chosen for its native async performance, typing support, and seamless integration with ML/forecasting libraries
* **Database:** PostgreSQL, a relational schema to handle POS orders, recipes/BOM, and inventory mappings

### 3. Data & POS Integration Services
* **Primary POS Ingestion:** Toast POS Developer API (Sandbox & Stakeholder Merchant Instance)
* **Secondary POS Targets:** Square Connect API & Clover Dev Sandbox (OAuth 2.0 ingestion)
* **API Exploration & Testing:** Postman (exploring Toast API endpoints, testing authentication, and saving example responses used as test fixtures)
* **Database (Relational):** PostgreSQL (Hosted via Supabase or Neon Serverless free tier)
* **Forecasting Environment:** Python (scikit-learn, statsmodels, pandas) executed locally and containerized for batch runs

### 4. Quality Assurance & CI/CD
* **Continuous Integration:** GitHub Actions pipelines for linting, type checking, and automated tests on every pull request to `master`
* **Frontend Unit Testing:** Vitest with React Testing Library
* **Backend Testing:** pytest (unit tests and integration tests against PostgreSQL)
* **End-to-End Testing:** Playwright (full user flows in a real browser, e.g. sign-up and login)
* **Code Coverage:** Codecov, with an 80% coverage target enforced on pull requests
* See the full specification on the [[Testing Plan and Continuous Integration]] page.
