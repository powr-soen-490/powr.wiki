### Status: Updated for Release 2 (Iteration 6, Dec 14): domain model and schema redrawn from the code on Dec 3; Iteration 6 changes listed in [Changes in Release 2 (Iteration 6)](#changes-in-release-2-iteration-6)
The tech stack was finalized in [Issue #2](https://github.com/powr-soen-490/powr/issues/2) (React + FastAPI + PostgreSQL; see the alternatives in [[Infrastructure and tools]]) and the first diagrams were produced in Iteration 1 under [Issue #4 - Spike: System Architecture & Domain Model Design](https://github.com/powr-soen-490/powr/issues/4). They have been updated to reflect what was built for Release 1 and, in [Changes in Release 2](#changes-in-release-2-iteration-5), in Iteration 5:

1. **Domain Model**: the key entities, their attributes, and their associations.
2. **System Architecture**: the major components (frontend, backend, database, external services) and how they communicate.
3. **System Sequence Diagram (Happy Path)**: the main success scenario from the user's perspective.

## Architectural style and why

POWR is a **modular monolith**: one deployable FastAPI backend, organised by business area, plus a React single-page app and one PostgreSQL database.

* **Why one backend, not microservices:** a team of 11 students, one restaurant in the pilot, and free-tier hosting with one always-on container ([[Deployment Plan and Infrastructure]]). Separate services would add deployment and network cost with no benefit at this scale.
* **Why modules:** each business area (POS sync, accounts, recipes, forecasting, vendors) lives in its own package with a fixed layering, `router -> service -> repository -> models`, so an area can be split out later if it ever needs to scale on its own.
* **Why an adapter for each POS:** all POS access goes through the `PosAdapter` interface and internal models (`integrations/pos/models.py`). Raw Toast payloads never leave `integrations/pos/toast/`. Adding Square ([U-S #31](https://github.com/powr-soen-490/powr/issues/45)) means writing one new adapter, with no change to import or forecasting code.
* **Why multi-tenant from day one:** every restaurant-owned table has a `restaurant_id`, and every query filters by it, so a second restaurant can be onboarded without a data migration. POS logins are scoped too: each restaurant's login is on its own `pos_connections` row since [PR #246](https://github.com/powr-soen-490/powr/pull/246).

## Changes since Iteration 1

The course asks us to describe only what changed in existing diagrams. Compared with the Iteration 1 design ([#4](https://github.com/powr-soen-490/powr/issues/4), [#12](https://github.com/powr-soen-490/powr/issues/12)) and our first database schema (`backend/db/01_init.sql`), these changes were made while building Release 1:

| Area | Iteration 1 design | Release 1 (built) | Why it changed |
|---|---|---|---|
| POS connection | One `POSIntegration` / `pos_integrations` record holding the provider, encrypted tokens and sync status | Split into `pos_connections` (which restaurant and POS location) and `pos_credentials` (the encrypted login and saved token) | The connection is restaurant data, while the login is a secret with its own encryption, token reuse and "Needs reconnect" state ([#48](https://github.com/powr-soen-490/powr/issues/48), [#173](https://github.com/powr-soen-490/powr/issues/173)) |
| Sales | `POSOrder` with a `subtotal` (`pos_orders`, `pos_order_line_items`) | `sales_orders` with `business_date`, plus `sales_order_lines` with quantity, price, modifiers and a voided flag; the old tables were dropped | Forecasting needs item-level quantities per restaurant business day, not order totals; voided lines must be kept but excluded ([#53](https://github.com/powr-soen-490/powr/issues/53), [#56](https://github.com/powr-soen-490/powr/issues/56)) |
| Menu | Not in the first schema | `menu_items` and `menu_modifiers` | Sales lines need a menu to match against, and modifiers ("extra feta") change ingredient usage, so recipes in U-S #5 must map them ([#57](https://github.com/powr-soen-490/powr/issues/57)) |
| Import runs | A `last_sync_timestamp` and `sync_status` on the integration | `sync_jobs`, one row per import, with a bookmark (`last_completed_date`) and counts | A long import can fail part-way; the bookmark lets it resume without re-importing days, and only one import per restaurant can run at a time ([#54](https://github.com/powr-soen-490/powr/issues/54), [#55](https://github.com/powr-soen-490/powr/issues/55)) |
| Accounts | Not in the first schema | `users`, `restaurant_memberships` with a role (`owner`, `kitchen_manager`), `invites`, `eula_acceptances` | U-S #1 and U-S #2 need roles, invitations and a recorded EULA acceptance ([#39](https://github.com/powr-soen-490/powr/issues/39)) |
| Vendors and ingredients | `vendors`, `ingredients` | Unchanged in Release 1; extended in Release 2 (below) | — |

The [domain model](#domain-model) and the [database schema](#database-schema-dec-3-2026) below were redrawn on Dec 3, 2026 from the SQL files, so they use these names.

## Changes in Release 2 (Iteration 5)

What changed in the design while building Iteration 5, compared with Release 1:

| Area | Release 1 | Release 2 (built in Iteration 5) | Why it changed |
|---|---|---|---|
| Recipes (U-S #5) | Planned as one `Recipe` linking a menu item to ingredients | `recipes` → `recipe_versions` (with `effective_from`) → `recipe_lines`, plus `recipe_modifier_lines` that add or remove an ingredient for a modifier ("extra feta") | Sales from last month must use the recipe that was valid then, so a change creates a new version instead of overwriting; modifiers change ingredient use ([PR #181](https://github.com/powr-soen-490/powr/pull/181), [#61](https://github.com/powr-soen-490/powr/issues/61)) |
| Ingredients | Name, vendor, pack size, unit cost, stock on hand | A `kind` and a `base_unit` (g, mL or each), `pack_size`, `pack_price` and `is_active`; **stock on hand removed** | Quantities are stored in one base unit so recipes and vendor packs can be compared; ingredients are archived, never deleted, so old recipe versions keep working; the stakeholder dropped inventory ([PR #181](https://github.com/powr-soen-490/powr/pull/181), [PR #201](https://github.com/powr-soen-490/powr/pull/201)) |
| Vendors (U-S #8) | `vendors` with an order minimum and lead time | `vendors` gain a phone, delivery weekdays, an order cut-off time and a source; new `vendor_items` with the pack description, pack size in the base unit, price per pack and one preferred vendor per ingredient | A recommended order needs to know which vendor sells each ingredient, in which pack, at what price and on which days it delivers ([PR #203](https://github.com/powr-soen-490/powr/pull/203), [#185](https://github.com/powr-soen-490/powr/issues/185)) |
| Accounts | Sign-up and login SQL in the router | A `modules/auth` service and repository; invite links built (hashed, one-time, rate-limited) | Routers must not hold SQL ([PR #201](https://github.com/powr-soen-490/powr/pull/201)); multi-user was then dropped by the stakeholder, so no page uses invites (U-S #2 not planned) |
| Unused schema | `pos_integrations` table | Removed | Replaced by `pos_connections` and `pos_credentials`; nothing used it ([PR #201](https://github.com/powr-soen-490/powr/pull/201)) |
| Forecasting | Planned | Baseline backtest script in `ml/` (seasonal naive and moving average), outside the app | Gives the accuracy XGBoost must beat before the model goes into `modules/forecasting` ([PR #200](https://github.com/powr-soen-490/powr/pull/200)) |

## Changes in Release 2 (Iteration 6)

What changed in the design while building Iteration 6 (Dec 2 – Dec 15), compared with Iteration 5. The [database schema](#database-schema-dec-3-2026) image is from Dec 3, so the new tables below are not in it yet.

| Area | Iteration 5 | Iteration 6 (built) | Why it changed |
|---|---|---|---|
| Accounts and restaurants | Sign-up created the user and the restaurant together | Sign-up creates only the user; a restaurant is added in the setup flow. A session has a *current restaurant* (none, or one of the user's memberships). New `restaurants` module: create, list, details, address, members, archive (`archived_at`, never deleted). `restaurant_onboarding_progress` remembers the setup steps | One account can belong to several restaurants, and an archived restaurant must keep its history ([PR #246](https://github.com/powr-soen-490/powr/pull/246), [PR #254](https://github.com/powr-soen-490/powr/pull/254)) |
| POS logins | One shared `pos_credentials` login | Each restaurant's login is stored, encrypted, on its own row of `pos_connections`; the POS service was split into `credential_service`, `connection_service`, `sales_service` and `import_service` | Release 1 feedback: credentials were not scoped by restaurant, and the service was past 500 lines ([PR #246](https://github.com/powr-soen-490/powr/pull/246), [PR #255](https://github.com/powr-soen-490/powr/pull/255)) |
| Security state | Failed logins and logouts kept in memory | `failed_login_attempts` and `revoked_sessions` tables; `users.session_version` ends every session after a password reset | Limits and logouts must survive a restart and be shared across workers ([PR #243](https://github.com/powr-soen-490/powr/pull/243), [PR #252](https://github.com/powr-soen-490/powr/pull/252)) |
| Email | None | `modules/email`: `send_email(to, template, data)` with templates in the repository; Resend in staging, a fake sender that records emails in tests | Password reset and invites need to email a link; a failed email must not fail the request ([PR #250](https://github.com/powr-soen-490/powr/pull/250)) |
| Password reset | None | `password_reset_tokens` (hashed, 1 hour, one use) and `password_reset_limits` | Users locked out of their account had no way back in ([PR #252](https://github.com/powr-soen-490/powr/pull/252)) |
| Joining powr | Anyone could sign up and create a restaurant | `access_requests` and the `access_requests` module: the powr team invites owners, and approves or declines requests. Team pages need `users.is_platform_admin` and answer 404 to everyone else | The stakeholder wants the powr team to approve every restaurant during the pilot ([PR #257](https://github.com/powr-soen-490/powr/pull/257)) |
| Forecasting | Baseline script in `ml/`, outside the app | `modules/forecasting`: one XGBoost model per dish, calendar and lag features, a restaurant-wide holiday multiplier learned from earlier years, a backtest against the baselines, saved `forecast_runs` and `dish_forecasts`. `forecast_schedules` (daily or weekly) is run by a separate worker process (`powr-forecast-staging` in `infra/render.yaml`) | Forecasts must be ready when the manager opens the app, without slowing down API requests ([PR #247](https://github.com/powr-soen-490/powr/pull/247), [PR #251](https://github.com/powr-soen-490/powr/pull/251)) |
| Frontend | Dashboard v2 at `/` | Dashboard v3 (new brand, setup flow) moved to `/app`; a public landing page at `/` in English and French (react-i18next); pages split into components under the 500-line limit | Release 1 feedback and the landing-page mockups ([PR #245](https://github.com/powr-soen-490/powr/pull/245), [PR #248](https://github.com/powr-soen-490/powr/pull/248), [PR #259](https://github.com/powr-soen-490/powr/pull/259), [PR #242](https://github.com/powr-soen-490/powr/pull/242), [PR #256](https://github.com/powr-soen-490/powr/pull/256)) |

### Database schema (Dec 3, 2026)

All 24 tables in `backend/db/` on `master`, with their keys and main columns. Every table with a `restaurant_id` belongs to one restaurant, and deleting the restaurant deletes its rows (`ON DELETE CASCADE`). Recipe lines use composite foreign keys on `(id, restaurant_id)`, so a recipe can only point at an ingredient or modifier of the same restaurant. There is no table for customers: orders hold items, quantities, prices and dates only.

```mermaid
erDiagram
    RESTAURANTS ||--o{ RESTAURANT_MEMBERSHIPS : has
    USERS ||--o{ RESTAURANT_MEMBERSHIPS : has
    RESTAURANTS ||--o{ INVITES : sends
    USERS ||--o{ EULA_ACCEPTANCES : accepts
    RESTAURANTS ||--o{ POS_CONNECTIONS : "connects (one per provider)"
    RESTAURANTS ||--o{ SYNC_JOBS : runs
    RESTAURANTS ||--o{ MENU_ITEMS : has
    RESTAURANTS ||--o{ MENU_MODIFIERS : has
    RESTAURANTS ||--o{ SALES_ORDERS : has
    SALES_ORDERS ||--|{ SALES_ORDER_LINES : contains
    MENU_ITEMS ||--o| RECIPES : "mapped by"
    RECIPES ||--|{ RECIPE_VERSIONS : "dated versions"
    RECIPE_VERSIONS ||--o{ RECIPE_LINES : uses
    RECIPE_VERSIONS ||--o{ RECIPE_MODIFIER_LINES : adjusts
    MENU_MODIFIERS ||--o{ RECIPE_MODIFIER_LINES : triggers
    INGREDIENTS ||--o{ RECIPE_LINES : "used in"
    INGREDIENTS ||--o{ RECIPE_MODIFIER_LINES : "used in"
    USERS |o--o{ RECIPE_VERSIONS : "created by"
    RESTAURANTS ||--o{ INGREDIENTS : has
    RESTAURANTS ||--o{ VENDORS : has
    VENDORS ||--o{ VENDOR_ITEMS : sells
    INGREDIENTS ||--o{ VENDOR_ITEMS : "bought as"
    MARKETPLACE_VENDORS ||--o{ MARKETPLACE_PRODUCTS : lists
    MARKETPLACE_VENDORS |o--o{ VENDORS : "copied into"
    MARKETPLACE_PRODUCTS |o--o{ VENDOR_ITEMS : "copied into"

    RESTAURANTS {
        uuid id PK
        varchar name
        varchar address_line1
        varchar city
        varchar region
        varchar postal_code
        varchar country "US or CA"
    }
    USERS {
        uuid id PK
        varchar email UK "lower-case"
        varchar password_hash "Argon2id"
    }
    RESTAURANT_MEMBERSHIPS {
        uuid id PK
        uuid user_id FK
        uuid restaurant_id FK
        varchar role "owner or kitchen_manager"
    }
    INVITES {
        uuid id PK
        uuid restaurant_id FK
        varchar email
        varchar role
        varchar token_hash UK
        timestamptz expires_at
        timestamptz accepted_at
        timestamptz revoked_at
    }
    EULA_ACCEPTANCES {
        uuid id PK
        uuid user_id FK
        varchar eula_version
        timestamptz accepted_at
    }
    POS_CREDENTIALS {
        uuid id PK
        varchar pos_name UK
        text client_id
        text client_secret "AES-256-GCM"
        text access_token "AES-256-GCM"
        timestamptz expires_at
        boolean needs_reconnect
    }
    POS_CONNECTIONS {
        uuid id PK
        uuid restaurant_id FK
        varchar provider
        varchar location_id
        varchar location_name
    }
    SYNC_JOBS {
        uuid id PK
        uuid restaurant_id FK
        varchar status "running, failed or done"
        date start_date
        date end_date
        date last_completed_date "resume bookmark"
        int orders_imported
        int items_imported
    }
    MENU_ITEMS {
        uuid id PK
        uuid restaurant_id FK
        varchar pos_item_id
        varchar name
        numeric price
        boolean is_active
    }
    MENU_MODIFIERS {
        uuid id PK
        uuid restaurant_id FK
        varchar pos_modifier_id
        varchar name
        varchar group_name
        numeric price
    }
    SALES_ORDERS {
        uuid id PK
        uuid restaurant_id FK
        varchar pos_order_id
        date business_date
        timestamptz opened_at
    }
    SALES_ORDER_LINES {
        uuid id PK
        uuid sales_order_id FK
        varchar pos_item_id
        varchar item_name
        numeric quantity
        numeric price
        jsonb modifiers
        boolean is_voided
    }
    RECIPES {
        uuid id PK
        uuid menu_item_id FK
    }
    RECIPE_VERSIONS {
        uuid id PK
        uuid recipe_id FK
        timestamptz effective_from
        varchar menu_item_name
        numeric menu_item_price
        uuid created_by FK
    }
    RECIPE_LINES {
        uuid id PK
        uuid recipe_version_id FK
        uuid ingredient_id FK
        numeric quantity "base unit"
        numeric entered_quantity
        varchar entered_unit
    }
    RECIPE_MODIFIER_LINES {
        uuid id PK
        uuid recipe_version_id FK
        uuid menu_modifier_id FK
        uuid ingredient_id FK
        varchar effect "add or remove"
        numeric quantity "base unit"
    }
    INGREDIENTS {
        uuid id PK
        uuid restaurant_id FK
        varchar name
        varchar kind "mass, volume or count"
        varchar base_unit "g, ml or each"
        numeric pack_size
        numeric pack_price
        boolean is_active
    }
    VENDORS {
        uuid id PK
        uuid restaurant_id FK
        varchar name
        numeric order_minimum_amount
        int lead_time_days
        int_array delivery_weekdays
        time order_cutoff_time
        uuid marketplace_vendor_id FK
    }
    VENDOR_ITEMS {
        uuid id PK
        uuid vendor_id FK
        uuid ingredient_id FK
        varchar pack_description
        numeric pack_size_base_unit
        numeric price_per_pack
        boolean is_preferred "one per ingredient"
        uuid marketplace_product_id FK
    }
    MARKETPLACE_VENDORS {
        uuid id PK
        varchar slug UK
        varchar name
        varchar city
        text_array delivery_postal_prefixes
        int_array delivery_weekdays
    }
    MARKETPLACE_PRODUCTS {
        uuid id PK
        uuid marketplace_vendor_id FK
        varchar sku
        varchar product_name
        numeric pack_size_base_unit
        numeric price_per_pack
        varchar price_source
    }
    MARKETPLACE_REFERENCE_PRICES {
        uuid id PK
        varchar ingredient_name
        numeric price_low
        numeric price_high
        varchar market_name
        date reported_on
    }
```

## Domain Model

Redrawn on Dec 3, 2026 from the SQL files in `backend/db/` on `master`, so it uses the names in the code (`PosConnection`, `SalesOrder`, `MenuModifier`, `SyncJob`). It replaces the Release 1 image, which still showed Iteration 1 names (`POSIntegration`, `POSOrder.subtotal`). Every class except `User`, `EulaAcceptance`, `PosCredential` and the three marketplace classes belongs to one `Restaurant`, and every query filters by it.

```mermaid
classDiagram
    direction LR

    class Restaurant {
        name
        address
    }
    class User {
        email
        passwordHash
    }
    class RestaurantMembership {
        role is owner or kitchen_manager
    }
    class Invite {
        email
        role
        tokenHash
        expiresAt
        acceptedAt
        revokedAt
    }
    class EulaAcceptance {
        eulaVersion
        acceptedAt
    }

    class PosConnection {
        provider
        locationId
        locationName
    }
    class PosCredential {
        posName
        clientId
        clientSecret, encrypted
        accessToken, encrypted
        expiresAt
        needsReconnect
    }
    class SyncJob {
        status is running, failed or done
        startDate
        endDate
        lastCompletedDate, resume bookmark
        ordersImported
        itemsImported
    }
    class MenuItem {
        posItemId
        name
        price
        isActive
    }
    class MenuModifier {
        posModifierId
        name
        groupName
        price
    }
    class SalesOrder {
        posOrderId
        businessDate
        openedAt
    }
    class SalesOrderLine {
        posItemId
        itemName
        quantity
        price
        modifiers
        isVoided
    }

    class Recipe
    class RecipeVersion {
        effectiveFrom
        menuItemName
        menuItemPrice
    }
    class RecipeLine {
        quantity in base unit
        enteredQuantity
        enteredUnit
    }
    class RecipeModifierLine {
        effect is add or remove
        quantity in base unit
    }
    class Ingredient {
        name
        kind is mass, volume or count
        baseUnit is g, ml or each
        packSize
        packPrice
        isActive
    }

    class Vendor {
        name
        orderMinimum
        leadTimeDays
        deliveryWeekdays
        orderCutoff
    }
    class VendorItem {
        packDescription
        packSizeBaseUnit
        pricePerPack
        isPreferred
    }
    class MarketplaceVendor {
        name
        city
        deliveryPostalPrefixes
        deliveryWeekdays
    }
    class MarketplaceProduct {
        sku
        productName
        packSizeBaseUnit
        pricePerPack
        priceSource
    }
    class MarketplaceReferencePrice {
        ingredientName
        priceLow
        priceHigh
        marketName
        reportedOn
    }

    User "1" -- "*" RestaurantMembership
    Restaurant "1" -- "*" RestaurantMembership
    Restaurant "1" -- "*" Invite
    User "1" -- "*" EulaAcceptance

    Restaurant "1" -- "0..1" PosConnection : Toast today
    PosConnection ..> PosCredential : signs in with
    Restaurant "1" -- "*" SyncJob : imports
    Restaurant "1" -- "*" MenuItem
    Restaurant "1" -- "*" MenuModifier
    Restaurant "1" -- "*" SalesOrder
    SalesOrder "1" *-- "1..*" SalesOrderLine
    SalesOrderLine ..> MenuItem : matched by posItemId

    MenuItem "1" -- "0..1" Recipe
    Recipe "1" *-- "1..*" RecipeVersion : dated
    RecipeVersion "1" *-- "*" RecipeLine
    RecipeVersion "1" *-- "*" RecipeModifierLine
    RecipeLine "*" --> "1" Ingredient
    RecipeModifierLine "*" --> "1" Ingredient
    RecipeModifierLine "*" --> "1" MenuModifier

    Restaurant "1" -- "*" Ingredient
    Restaurant "1" -- "*" Vendor
    Vendor "1" *-- "*" VendorItem
    VendorItem "*" --> "1" Ingredient
    Vendor "*" ..> "0..1" MarketplaceVendor : copied from
    VendorItem "*" ..> "0..1" MarketplaceProduct : copied from
    MarketplaceVendor "1" *-- "*" MarketplaceProduct
```

The domain model has three groups of entities:

* **Accounts and access:** a `User` belongs to one or more `Restaurant`s through a `RestaurantMembership` with a role (`owner` or `kitchen_manager`). Owners can `Invite` kitchen managers by email; only a hash of the invite token is stored. Every user must accept the current EULA version (`EulaAcceptance`) before using the app.
* **POS data (imported):** a restaurant has one `PosConnection` per provider (Toast today, Square next), holding the POS location. The import copies the POS menu into `MenuItem` and `MenuModifier`, and each check into a `SalesOrder` with its `SalesOrderLine`s. Each line keeps the quantity, price, modifiers and a voided flag; the order keeps the restaurant's `business_date` (a 1 a.m. sale belongs to the previous night). A `SyncJob` records each import run, with a bookmark (`last_completed_date`) so a failed import can resume.
* **Recipes and vendors (built in Iteration 5):** a `MenuItem` has a `Recipe` with dated `RecipeVersion`s; each version lists the `Ingredient`s it uses in their base unit, and how each `MenuModifier` adds or removes an ingredient. `Ingredient`s are bought from `Vendor`s as `VendorItem`s (pack size, price, one preferred vendor per ingredient); see [Changes in Release 2](#changes-in-release-2-iteration-5).
* **Ordering (planned, Iterations 6–8):** forecasts of dish sales are turned into ingredient demand through the recipe version valid on each day (U-S #6, #7), and recommended orders are grouped by vendor in their packs (U-S #10).

No customer data is part of the model: orders hold items, quantities, prices and dates only.

### Database schema at Release 1 (image, Dec 1)
<img height="2000" alt="Untitled" src="https://github.com/user-attachments/assets/ec164126-dc34-4a8a-ac6f-23bc12882fb1" />


## System Architecture
<p align="center">
  <img width="720" alt="System architecture" src="https://github.com/user-attachments/assets/b5a71ee1-a89a-4543-b8ca-959ca255b9e6" />
</p>

| Component | Technology | Responsibility | Where in the code |
|---|---|---|---|
| Web app | React + TypeScript (Vite), hosted on Vercel | Pages for sign-up, Toast connection, sales import and the dashboard; calls the API under `/api/*` | `frontend/src/` |
| API | FastAPI (Python 3.12), hosted on Render | Authentication, restaurant scoping, POS connection, sales import, sales summary; since Iteration 5, recipes and ingredients (`/api/menu-items`, `/api/ingredients`) and vendors (`/api/vendors`, CSV import); since Iteration 6, restaurants, password reset, access requests (powr team only) and forecasts | `backend/app/api/`, `backend/app/modules/` (`auth`, `pos`, `recipes`, `vendors`, `marketplace`, `invites`, `restaurants`, `access_requests`, `email`, `forecasting`) |
| Background import | Runs inside the API process | Fetches Toast orders one business day at a time and saves a bookmark after each day | `modules/pos/import_service.py` |
| POS integration layer | `PosAdapter` + `ToastAdapter` | Talks to Toast (login, token reuse, paging, retries) and returns internal models only | `backend/app/integrations/pos/` |
| Database | PostgreSQL 16 on Neon | Accounts, POS connections, imported menus and sales, import jobs, recipes, vendors and vendor items | `backend/db/` (scripts applied on every start) |
| Forecast worker (Iteration 6) | Separate Render worker running `modules/forecasting/scheduler.py` | Runs each restaurant's daily or weekly forecast schedule and saves the results; needs a paid Render plan, so it is not running on staging yet ([[Budget]]) | `backend/app/modules/forecasting/`, `infra/render.yaml` |
| Email (Iteration 6) | Resend | Sends password-reset, invite and access-request emails | `backend/app/modules/email/`, `backend/app/integrations/email/` |
| Feature flags | Flagsmith | Turns features on or off per environment without a deploy | `core/feature_flags.py`, `FeatureFlagsProvider.tsx` |
| External: Toast API | REST, OAuth client credentials | Source of menus and orders | — |

**How they communicate:**
1. The browser loads the React app from Vercel. Vercel forwards every `/api/*` request to the Render API, so the browser only ever talks to one origin and the session cookie stays first-party.
2. The API checks the session cookie against the database on every request and resolves the user's restaurant and role.
3. For POS work, the API builds a `ToastAdapter` from the saved, encrypted credentials. The adapter reuses the saved Toast token and only logs in again when it expires (Toast recommends at most 2 logins per hour).
4. Imports run in the background: the user starts one, the API returns immediately, and the page polls the import's status.
5. Every merge to `master` deploys the API to Render and the web app to Vercel; a workflow then checks `/health` on staging ([[Deployment Plan and Infrastructure]]).

**Built in Iteration 5:** the recipes module (U-S #5) and the vendors module (U-S #8). **Built in Iteration 6:** the forecasting module, its scheduled worker and the forecast pages ([#183](https://github.com/powr-soen-490/powr/issues/183), [#202](https://github.com/powr-soen-490/powr/issues/202)), email, password reset, restaurants and access requests. **Planned:** ingredient usage (U-S #6, [#184](https://github.com/powr-soen-490/powr/issues/184)), recommended orders, and moving the schema to Alembic migrations ([#204](https://github.com/powr-soen-490/powr/issues/204)).

## System Sequence Diagram (Happy Path)
<p align="center">
  <img width="560" alt="System sequence diagram" src="https://github.com/user-attachments/assets/a3af561d-ab2f-4863-8805-56ebcf998084" />
</p>

The happy path, step by step:
1. The owner signs up, accepts the EULA and creates the restaurant (U-S #1).
2. The owner enters the Toast client ID and secret. POWR checks them with Toast, finds the restaurant on its own, and saves the connection (U-S #3).
3. The owner chooses a date range and starts an import. POWR imports the menu and then the sales, one business day at a time (U-S #4).
4. The owner maps each dish to its ingredients, and enters vendors with their packs and prices (U-S #5, U-S #8; built in Iteration 5).
5. *(Release 2)* POWR forecasts dish sales for the next 14 days and converts them into ingredient demand (U-S #6, U-S #7).
6. *(Release 2)* POWR recommends an order per vendor; the owner reviews, edits and approves it (U-S #10).

Steps 1–3 are built and signed off by the stakeholder, step 4 was built in Iteration 5, and steps 5–6 are the rest of the Release 2 plan ([[Iterations and Releases]]). The diagram image still says "kitchen manager": since Nov 30 the owner does these steps himself, and the image will be redrawn with the forecast steps.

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
