### 1. Project Management & Collaboration
* **Source Control:** GitHub (Git workflow with branch protection on `master`)
* **Project Tracking:** GitHub Projects (Kanban board synced to milestones and user stories)
* **Documentation & Wiki:** GitHub Wiki (Sprint reviews, architecture, ADRs)
* **Team Communication:** Discord (Asynchronous announcements, team polling, and task coordination)

### 2. Core Application Stack (Under Active Evaluation)
The team is currently finalizing the core application stack to balance developer familiarity across our 11 contributors with the system's data-processing needs:
* **Frontend Candidates:** React / Next.js / Angular
* **Backend Candidates:** Node.js (Express) / Python (FastAPI/Django) / Java (Spring) / PHP (Laravel)
* **Decision Tracking:** Final stack selection is being coordinated via team review:
  * [Issue #2 - Spike: Tech Stack Evaluation & Framework Selection](https://github.com/gabrielshufelt/powr/issues/2)

### 3. Data & POS Integration Services
* **Primary POS Ingestion:** Toast POS Developer API (Sandbox & Stakeholder Merchant Instance)
* **Secondary POS Targets:** Square Connect API & Clover Dev Sandbox (OAuth 2.0 ingestion)
* **Database (Relational):** PostgreSQL (Hosted via Supabase or Neon Serverless free tier)
* **Forecasting Environment:** Python (scikit-learn, statsmodels, pandas) executed locally and containerized for batch runs

### 4. Quality Assurance & CI/CD
* **Continuous Integration & Testing:** GitHub Actions automated pipelines, static analysis, and multi-tier testing strategies (unit, integration, and POS ingestion mocks) — see the full specification on the [[Testing Plan and Continuous Integration]] page.