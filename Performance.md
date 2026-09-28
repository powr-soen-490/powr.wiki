### Status: Requirements Defined (Validation in Later Iterations)
The system's performance targets are outlined below based on kitchen operational needs. Automated load testing and profiling will take place once core services are implemented.

### 1. Dashboard & User Interface
* **Initial Page Load:** Under 2.0 seconds on standard restaurant tablet/Wi-Fi connections.
* **UI Interactions:** Table sorting, inventory adjustments, and order edits must update the screen in under 100 milliseconds.

### 2. POS Sync & Forecasting Computation
* **Daily Ingestion:** Ingesting a day's worth of POS transactions (~500–1,500 sales tickets) should process in under 60 seconds during nightly sync.
* **Forecast Execution:** Calculating 14-day ingredient projections across the restaurant menu should finish within 15 seconds.

### 3. Scalability Constraints
* Queries and database connections must remain within free-tier cloud limits without connection timeouts during peak usage.