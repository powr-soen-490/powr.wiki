### 1. Data Classification & Perimeter Defense
* **Zero Customer PII Ingestion:** POWR explicitly restricts ingestion to sales line items, menu items, timestamps, and aggregate totals. Customer names, credit card numbers, CVVs, and billing addresses are discarded at the ingestion gateway to ensure compliance with PIPEDA and Quebec Law 25.
* **Tenant Isolation:** Multi-tenant architecture ensures strict row-level or schema-level segregation. Restaurant data for Mykonos Grill is inaccessible to any other tenant account via parameterized queries and tenant ID authorization scopes.

### 2. Authentication, Secrets & API Security
* **POS OAuth Token Management:** Refresh tokens and OAuth credentials for Toast/Square/Clover are encrypted at rest using AES-256 and never committed to version control.
* **Environment Secret Segregation:** Production keys and database credentials reside exclusively in container environment variables or cloud secret managers, segregated from developer local `.env` files.
* **Role-Based Access Control (RBAC):** Distinction between `Admin/Owner` (billing, POS integration settings) and `Kitchen Staff/Manager` (viewing forecasts, editing prep/order lists).

### 3. CI/CD Static Security & Vulnerability Scanning
* **Dependency Scanning:** Automated dependency auditing (`npm audit`, `pip-audit`, or Dependabot) integrated into GitHub Actions to flag vulnerable packages prior to merging into `master`.
* **Static Application Security Testing (SAST):** CodeQL / SonarCloud integration on pull requests to detect common OWASP Top 10 vulnerabilities (SQL injection, unsafe deserialization, cross-site scripting).

### 4. Implementation Tracking
* Core secret isolation, credential management, and automated dependency scanning are actively tracked and executed under [Issue #3 - Spike: Implement Secure Secret Management & Data Isolation Policies](https://github.com/gabrielshufelt/powr/issues/3).