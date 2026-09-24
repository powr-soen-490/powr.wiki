# User Consent and End-User License Agreement (EULA)

## 1. End-User License Agreement (EULA)
POWR (Predictive Ordering Waste Reduction) is licensed under the MIT License (refer to the `LICENSE` file in the root repository). 

### Disclaimer of Warranty & Limitation of Liability
* **As-Is Provision:** The software is provided "as is", without warranty of any kind, express or implied.
* **Forecasting & Purchasing Disclaimer:** POWR generates recommended order quantities based on statistical models, historical sales data, and trend assumptions. Kitchen managers and restaurant operators retain final operational authority and discretion over all supplier purchase orders.
* **No Financial Liability:** The developers, contributors, and Concordia University shall not be held liable for any financial losses, inventory shortages, stockouts, spoilage, vendor minimum penalties, or operational disruptions resulting directly or indirectly from the software's recommendations.

## 2. User Consent & Data Governance
By authenticating a Point of Sale (POS) account (e.g., Toast, Square, Clover) and using POWR, the user consents to the following data practices:

### Data Ingestion & Usage
* **Historical & Real-Time Sales Data:** Retrieval of itemized sales history, dish quantities sold, order timestamps, and check data via POS OAuth integration.
* **Menu & Recipe Mappings:** Ingestion and storage of menu items, custom ingredient lists, and unit conversion ratios configured by the kitchen staff.
* **Vendor & Inventory Parameters:** User-entered pack sizes, vendor minimum thresholds, and on-hand stock records.

### Data Privacy & Storage
* **Operational Scope:** Data ingested from the restaurant is utilized solely to train and run the demand-forecasting and order-generation models for that establishment.
* **Credentials Security:** POS API tokens and OAuth access tokens are securely managed using industry-standard environment secret practices and are never committed to public repositories.
* **No Consumer PII:** POWR ingests dish itemization and aggregate check sales metrics. POWR does not ingest, store, or process consumer credit card details, customer names, or personal patron identification.