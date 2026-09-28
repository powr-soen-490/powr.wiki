### 1. Git Workflow & Branching
* **Default Branch:** Protected `master` branch. Direct pushes are disabled; all changes require an approved Pull Request.
* **Branch Naming Pattern:** `<type>/<issue-number>-<short-description>`
  * *Features:* `feat/12-toast-webhook-listener`
  * *Bug fixes:* `fix/24-order-rounding-error`
  * *Spikes / Investigations:* `spike/1-pos-auth`
  * *Documentation:* `docs/15-architecture-diagram`
* **Commit Messages:** Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format (`<type>(<scope>): <description>`).


***


### 2. Standard Language & Code Conventions
Depending on the final components selected in [Issue #2](https://github.com/gabrielshufelt/powr/issues/2), development adheres to the following standard online conventions:

* **TypeScript / JavaScript (Frontend/Backend):** [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
* **Python (Data Science & Forecasting):** [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)
* **Java (Backend Candidate):** [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
* **PHP (Backend Candidate):** [PSR-12: Extended Coding Style](https://www.php-fig.org/psr/psr-12/)
* etc...

***


### 3. General Formatting Rules
* **Components / Classes:** `PascalCase` across all stacks (e.g., `ForecastService`, `InventoryTable`).
* **Environment Variables & Secrets:** `UPPER_SNAKE_CASE` (e.g., `TOAST_API_KEY`, `DATABASE_URL`).
* **Formatting Enforcement:** Enforced in CI via standard formatters (`Prettier` for web/JS, `Black` / `Flake8` for Python).