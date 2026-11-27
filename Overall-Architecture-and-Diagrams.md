### Status: Updated for Release 1 (Iteration 4)
The tech stack was finalized in [Issue #2](https://github.com/powr-soen-490/powr/issues/2) (React + FastAPI + PostgreSQL; see the alternatives in [[Infrastructure and tools]]) and the first diagrams were produced in Iteration 1 under [Issue #4 - Spike: System Architecture & Domain Model Design](https://github.com/powr-soen-490/powr/issues/4). They have been updated to reflect what was built for Release 1:

1. **Domain Model**: the key entities, their attributes, and their associations.
2. **System Architecture**: the major components (frontend, backend, database, external services) and how they communicate.
3. **System Sequence Diagram (Happy Path)**: the main success scenario from the user's perspective.

## Architectural style and why

POWR is a **modular monolith**: one deployable FastAPI backend, organised by business area, plus a React single-page app and one PostgreSQL database.

* **Why one backend, not microservices:** a team of 11 students, one restaurant in the pilot, and free-tier hosting with one always-on container ([[Deployment Plan and Infrastructure]]). Separate services would add deployment and network cost with no benefit at this scale.
* **Why modules:** each business area (POS sync, accounts, recipes, forecasting, vendors) lives in its own package with a fixed layering, `router -> service -> repository -> models`, so an area can be split out later if it ever needs to scale on its own.
* **Why an adapter for each POS:** all POS access goes through the `PosAdapter` interface and internal models (`integrations/pos/models.py`). Raw Toast payloads never leave `integrations/pos/toast/`. Adding Square ([U-S #31](https://github.com/powr-soen-490/powr/issues/45)) means writing one new adapter, with no change to import or forecasting code.
* **Why multi-tenant from day one:** every restaurant-owned table has a `restaurant_id`, and every query filters by it, so a second restaurant can be onboarded without a data migration. (Known gap: POS credentials are not yet scoped; see [[Security]].)

## Changes since Iteration 1

The course asks us to describe only what changed in existing diagrams. Compared with the Iteration 1 design ([#4](https://github.com/powr-soen-490/powr/issues/4), [#12](https://github.com/powr-soen-490/powr/issues/12)) and our first database schema (`backend/db/01_init.sql`), these changes were made while building Release 1:

| Area | Iteration 1 design | Release 1 (built) | Why it changed |
|---|---|---|---|
| POS connection | One `POSIntegration` / `pos_integrations` record holding the provider, encrypted tokens and sync status | Split into `pos_connections` (which restaurant and POS location) and `pos_credentials` (the encrypted login and saved token) | The connection is restaurant data, while the login is a secret with its own encryption, token reuse and "Needs reconnect" state ([#48](https://github.com/powr-soen-490/powr/issues/48), [#173](https://github.com/powr-soen-490/powr/issues/173)) |
| Sales | `POSOrder` with a `subtotal` (`pos_orders`, `pos_order_line_items`) | `sales_orders` with `business_date`, plus `sales_order_lines` with quantity, price, modifiers and a voided flag; the old tables were dropped | Forecasting needs item-level quantities per restaurant business day, not order totals; voided lines must be kept but excluded ([#53](https://github.com/powr-soen-490/powr/issues/53), [#56](https://github.com/powr-soen-490/powr/issues/56)) |
| Menu | Not in the first schema | `menu_items` and `menu_modifiers` | Sales lines need a menu to match against, and modifiers ("extra feta") change ingredient usage, so recipes in U-S #5 must map them ([#57](https://github.com/powr-soen-490/powr/issues/57)) |
| Import runs | A `last_sync_timestamp` and `sync_status` on the integration | `sync_jobs`, one row per import, with a bookmark (`last_completed_date`) and counts | A long import can fail part-way; the bookmark lets it resume without re-importing days, and only one import per restaurant can run at a time ([#54](https://github.com/powr-soen-490/powr/issues/54), [#55](https://github.com/powr-soen-490/powr/issues/55)) |
| Accounts | Not in the first schema | `users`, `restaurant_memberships` with a role (`owner`, `kitchen_manager`), `invites`, `eula_acceptances` | U-S #1 and U-S #2 need roles, invitations and a recorded EULA acceptance ([#39](https://github.com/powr-soen-490/powr/issues/39)) |
| Vendors and ingredients | `vendors`, `ingredients` | Unchanged; used from Release 2 (U-S #5, #6, #8) | — |

The Release 1 domain model image below still shows some Iteration 1 names (`POSIntegration`, `POSOrder.subtotal`); the database schema diagram under it reflects the code and will replace it when the image is redrawn.

## Domain Model
<p align="center">
  <img width="820" alt="Domain model" src="https://github.com/user-attachments/assets/30e74ef5-64ea-4b6b-96b8-7fc4b5ea2c8f" />
</p>

The domain model has three groups of entities:

* **Accounts and access:** a `User` belongs to one or more `Restaurant`s through a `RestaurantMembership` with a role (`owner` or `kitchen_manager`). Owners can `Invite` kitchen managers by email; only a hash of the invite token is stored. Every user must accept the current EULA version (`EulaAcceptance`) before using the app.
* **POS data (imported):** a restaurant has one `PosConnection` per provider (Toast today, Square next), holding the POS location. The import copies the POS menu into `MenuItem` and `MenuModifier`, and each check into a `SalesOrder` with its `SalesOrderLine`s. Each line keeps the quantity, price, modifiers and a voided flag; the order keeps the restaurant's `business_date` (a 1 a.m. sale belongs to the previous night). A `SyncJob` records each import run, with a bookmark (`last_completed_date`) so a failed import can resume.
* **Ordering (planned for Release 2):** `Recipe` links a `MenuItem` to the `Ingredient`s and quantities it uses; `Ingredient`s are bought from `Vendor`s in pack sizes. Forecasts of dish sales are turned into ingredient demand through recipes, and recommended orders are grouped by vendor.

No customer data is part of the model: orders hold items, quantities, prices and dates only.

### Current database schema (Release 1)
Generated from the SQL scripts in `backend/db/`. This is the source of truth while the diagram above is being redrawn.

```mermaid
erDiagram
    restaurants ||--o{ restaurant_memberships : has
    users ||--o{ restaurant_memberships : has
    users ||--o{ eula_acceptances : accepts
    restaurants ||--o{ invites : sends
    restaurants ||--o{ pos_connections : "connects to POS"
    restaurants ||--o{ menu_items : sells
    restaurants ||--o{ menu_modifiers : offers
    restaurants ||--o{ sales_orders : records
    sales_orders ||--|{ sales_order_lines : contains
    restaurants ||--o{ sync_jobs : runs
    restaurants ||--o{ vendors : "buys from"
    restaurants ||--o{ ingredients : stocks
    vendors |o--o{ ingredients : supplies

    restaurants {
        uuid id PK
        string name
    }
    users {
        uuid id PK
        string email
        string password_hash
    }
    restaurant_memberships {
        uuid user_id FK
        uuid restaurant_id FK
        string role "owner or kitchen_manager"
    }
    invites {
        uuid restaurant_id FK
        string email
        string role
        string token_hash
        timestamptz expires_at
        timestamptz revoked_at
    }
    eula_acceptances {
        uuid user_id FK
        string eula_version
        timestamptz accepted_at
    }
    pos_connections {
        uuid restaurant_id FK
        string provider
        string location_id
        string location_name
    }
    menu_items {
        uuid restaurant_id FK
        string pos_item_id
        string name
        numeric price
        boolean is_active
    }
    menu_modifiers {
        uuid restaurant_id FK
        string pos_modifier_id
        string name
        string group_name
        numeric price
    }
    sales_orders {
        uuid restaurant_id FK
        string pos_order_id
        date business_date
        timestamptz opened_at
    }
    sales_order_lines {
        uuid sales_order_id FK
        string pos_item_id
        string item_name
        numeric quantity
        numeric price
        jsonb modifiers
        boolean is_voided
    }
    sync_jobs {
        uuid restaurant_id FK
        string status "running, failed, done"
        date start_date
        date end_date
        date last_completed_date
    }
    vendors {
        uuid restaurant_id FK
        string name
        numeric order_minimum_amount
        int lead_time_days
    }
    ingredients {
        uuid restaurant_id FK
        uuid vendor_id FK
        string name
        numeric pack_size_quantity
        string pack_unit
        numeric unit_cost
        numeric current_stock_on_hand
    }
```

Not shown: `pos_credentials` (the encrypted Toast login, currently one per app instead of one per restaurant, see [[Security]]), and the unused `pos_integrations` table, which will be removed.

## System Architecture
<p align="center">
  <img width="720" alt="System architecture" src="https://github.com/user-attachments/assets/b5a71ee1-a89a-4543-b8ca-959ca255b9e6" />
</p>

| Component | Technology | Responsibility | Where in the code |
|---|---|---|---|
| Web app | React + TypeScript (Vite), hosted on Vercel | Pages for sign-up, Toast connection, sales import and the dashboard; calls the API under `/api/*` | `frontend/src/` |
| API | FastAPI (Python 3.12), hosted on Render | Authentication, restaurant scoping, POS connection, sales import, sales summary | `backend/app/api/`, `backend/app/modules/` |
| Background import | Runs inside the API process | Fetches Toast orders one business day at a time and saves a bookmark after each day | `modules/pos/import_service.py` |
| POS integration layer | `PosAdapter` + `ToastAdapter` | Talks to Toast (login, token reuse, paging, retries) and returns internal models only | `backend/app/integrations/pos/` |
| Database | PostgreSQL 16 on Neon | Accounts, POS connections, imported menus and sales, import jobs | `backend/db/` |
| Feature flags | Flagsmith | Turns features on or off per environment without a deploy | `core/feature_flags.py`, `FeatureFlagsProvider.tsx` |
| External: Toast API | REST, OAuth client credentials | Source of menus and orders | — |

**How they communicate:**
1. The browser loads the React app from Vercel. Vercel forwards every `/api/*` request to the Render API, so the browser only ever talks to one origin and the session cookie stays first-party.
2. The API checks the session cookie against the database on every request and resolves the user's restaurant and role.
3. For POS work, the API builds a `ToastAdapter` from the saved, encrypted credentials. The adapter reuses the saved Toast token and only logs in again when it expires (Toast recommends at most 2 logins per hour).
4. Imports run in the background: the user starts one, the API returns immediately, and the page polls the import's status.
5. Every merge to `master` deploys the API to Render and the web app to Vercel; a workflow then checks `/health` on staging ([[Deployment Plan and Infrastructure]]).

**Planned in Release 2:** a recipes module (U-S #5), ingredient translation (U-S #6), and a forecasting module that trains an XGBoost model on a schedule with GitHub Actions (U-S #7).

## System Sequence Diagram (Happy Path)
<p align="center">
  <img width="560" alt="System sequence diagram" src="https://github.com/user-attachments/assets/a3af561d-ab2f-4863-8805-56ebcf998084" />
</p>

The happy path, step by step:
1. The owner signs up, accepts the EULA and creates the restaurant (U-S #1).
2. The owner enters the Toast client ID and secret. POWR checks them with Toast, finds the restaurant on its own, and saves the connection (U-S #3).
3. The owner chooses a date range and starts an import. POWR imports the menu and then the sales, one business day at a time (U-S #4).
4. *(Release 2)* The kitchen manager maps each dish to its ingredients (U-S #5).
5. *(Release 2)* POWR forecasts dish sales for the next 14 days and converts them into ingredient demand (U-S #6, U-S #7).
6. *(Release 2)* POWR recommends an order per vendor; the kitchen manager reviews, edits and approves it (U-S #10).

Steps 1–3 are built and signed off by the stakeholder; steps 4–6 are the Release 2 plan ([[Iteration and Release Notes]]).

## Iteration 1 Diagrams
The original diagrams from Iteration 1 are kept below for reference.

<details>
<summary>Show Iteration 1 diagrams</summary>

### Domain Model (Iteration 1)
<img width="731" height="966" alt="domain-diagram-capstone" src="https://github.com/user-attachments/assets/a1cb43de-7893-41af-9eef-597328b39350" />

### System Architecture (Iteration 1)
<img width="731" height="966" alt="system-architecture-capstone" src="https://github.com/user-attachments/assets/5c894196-3bea-45eb-858c-67d171285660" />

### System Sequence Diagram (Iteration 1)
<img width="731" height="966" alt="POWR_ssd" src="https://github.com/user-attachments/assets/88afaad2-e81e-4d91-affd-d9f15058f9ff" />

</details>
