### Status: In Progress
Testing tooling and automated CI pipelines are actively planned around the stack decision in [Issue #2](https://github.com/gabrielshufelt/powr/issues/2) and the deployment evaluation in [Issue #5](https://github.com/gabrielshufelt/powr/issues/5).

### 1. Testing Strategy
* **Unit Testing:** Will focus on core calculation logic, such as converting menu sales into ingredient usage (recipe decomposition) and forecast projection math.
* **POS Ingestion Testing (Mocks):** Because third-party POS APIs have rate limits and authentication restrictions, automated tests will run against static JSON check payloads rather than live sandbox calls.
* **UI/Manual Verification:** Kitchen workflows (updating stock counts, reviewing weekly order suggestions) will be verified locally and via preview deployments before production merges.

### 2. Continuous Integration Pipeline (GitHub Actions)
Once the repository base structure is initialized, a minimal GitHub Actions workflow will run on all pull requests to `master`:
* **Code Formatting & Linting:** Automated checks to ensure pull requests follow team conventions agreed upon in the Naming Conventions wiki.
* **Automated Test Suite:** Runs unit and mock integration test suites before code can be merged.
* **Dependency & Secret Checks:** Automated repository secret scanning and Dependabot alerts as outlined in [Issue #3](https://github.com/gabrielshufelt/powr/issues/3).