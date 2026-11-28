### Status: Hi-fi mockups of every screen done in Canva (Nov 2026); Dashboard v1 built with mock data; Dashboard v2 in planning ([#190](https://github.com/powr-soen-490/powr/issues/190), [#191](https://github.com/powr-soen-490/powr/issues/191))

This page shows how the dashboard was designed: from requirements, to rough sketches, to design foundations, to clickable hi-fi mockups, and how stakeholder feedback changed it.

## Design process

| Step | What we did | When | Link |
|---|---|---|---|
| 1. Requirements | Listed the v1 pages and what each must show, from the [[Personas]] and user stories | Iteration 2 | [#18](https://github.com/powr-soen-490/powr/issues/18) |
| 2. Rough sketches | Two sketches per page, reviewed as a team | Oct 13–14 | [#19](https://github.com/powr-soen-490/powr/issues/19), [PR #126](https://github.com/powr-soen-490/powr/pull/126) |
| 3. Sketch review | Team feedback in Meeting 4 (Oct 13); updated sketches for Dashboard, Inventory, Menu Mapping, Recommended Orders, Forecast and Settings | Oct 14 | `docs/design/sketches/` |
| 4. Design foundations | Colours, typography, spacing, data components and interactive components | Oct 16 | [#20](https://github.com/powr-soen-490/powr/issues/20), [PR #128](https://github.com/powr-soen-490/powr/pull/128) |
| 5. Hi-fi mockups | Clickable React pages for every v1 screen, with empty, loading and error states, using mock data | Oct 24–27 | [#21](https://github.com/powr-soen-490/powr/issues/21), [PR #133](https://github.com/powr-soen-490/powr/pull/133), [#119](https://github.com/powr-soen-490/powr/issues/119)–[#124](https://github.com/powr-soen-490/powr/issues/124) |
| 6. Stakeholder walkthrough | Walked John through every page at Release 1 sign-off | Nov 17 | Meeting 7 in [[Meeting Minutes]] |
| 7. Hi-fi mockups in Canva | Redesigned every screen with the POWR brand, real Mykonos Grill menu items, and stakeholder feedback (e.g. marking Toast extras such as soda as "Not an ingredient"); added a 3-step onboarding (sign up, connect Toast, map best sellers) | Nov 2026 | [Canva design](https://www.canva.com/d/hZ3DfgDPUiAvLcl), [`docs/design/mockups/`](https://github.com/powr-soen-490/powr/tree/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups) |

The hi-fi mockups are React components rather than static images, so the stakeholder can click through them on staging: https://powr-rho.vercel.app

## Hi-fi mockups (Canva)

The latest design for every screen. Source: [Canva design](https://www.canva.com/d/hZ3DfgDPUiAvLcl); exported images in [`docs/design/mockups/`](https://github.com/powr-soen-490/powr/tree/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups).

| Screen | What it shows | User story |
|---|---|---|
| [Home](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/01-home.png) | What needs attention first (ingredients running out, orders to approve, unmapped dishes) and how POWR is doing: waste and cost avoided, forecast accuracy, food cost, ordered vs. used | [#119](https://github.com/powr-soen-490/powr/issues/119) |
| [Recommended orders](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/03-recommended-orders.png) | One order per supplier from the 14-day forecast; each line says why; the manager can change any quantity and approves before anything is sent | [#121](https://github.com/powr-soen-490/powr/issues/121), U-S #10 |
| [Forecast](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/04-forecast.png) | Ingredients that run out this week, daily usage chart, when to reorder | [#120](https://github.com/powr-soen-490/powr/issues/120), U-S #7 |
| [Inventory & vendors](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/05-inventory-and-vendors.png) | Stock, pack sizes, prices and delivery times per vendor; items missing details flagged | [#124](https://github.com/powr-soen-490/powr/issues/124), U-S #8 |
| [Menu mapping](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/06-menu-mapping.png) | Dishes sorted by sales so best sellers are mapped first; ingredients per order; Toast modifiers linked to ingredients | [#123](https://github.com/powr-soen-490/powr/issues/123), U-S #5 |
| [Settings](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/07-settings.png) | Restaurant and account, units, light or dark theme, email notifications | [#122](https://github.com/powr-soen-490/powr/issues/122) |
| [Log in](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/08-login.png), [Sign up](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/09-sign-up.png), [Toast connection](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/10-toast-connection.png) | 3-step onboarding: create the account, connect Toast, map the best sellers | [#125](https://github.com/powr-soen-490/powr/issues/125), [#49](https://github.com/powr-soen-490/powr/issues/49) |

<p align="center">
  <img width="100%" alt="Home mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/01-home.png?raw=true" />
</p>
<p align="center">
  <img width="49%" alt="Recommended orders mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/03-recommended-orders.png?raw=true" />
  <img width="49%" alt="Forecast mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/04-forecast.png?raw=true" />
</p>
<p align="center">
  <img width="49%" alt="Inventory and vendors mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/05-inventory-and-vendors.png?raw=true" />
  <img width="49%" alt="Menu mapping mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/06-menu-mapping.png?raw=true" />
</p>
<p align="center">
  <img width="49%" alt="Settings mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/07-settings.png?raw=true" />
  <img width="49%" alt="Toast connection mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/10-toast-connection.png?raw=true" />
</p>
<p align="center">
  <img width="49%" alt="Log in mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/08-login.png?raw=true" />
  <img width="49%" alt="Sign up mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/09-sign-up.png?raw=true" />
</p>

**How the Home page changed** (compare with the [earlier version](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/02-home-earlier-version.png)):
* **Savings first:** the money and food saved this month ($610, 42 kg) moved from two small metric cards into a large banner at the top, with the weekly over-ordering trend, so the value of POWR is the first thing the owner sees.
* **Running out ranked above everything else:** "Eggs run out Saturday" now comes before "orders to approve", because the stakeholder fears running out more than over-ordering (see [[Risks]] #9).
* **Concrete wording:** "Forecast needs 18 dozen more than you have" became "You have 60 eggs. The forecast needs 81 by Saturday night", and the action names the supplier ("Add to Costco order").
* **Navigation:** Inventory and Vendors merged into one page, Settings moved into the main menu, and the new POWR logo and Greek-key pattern replaced the placeholder brand.

## Brand identity

The colours, fonts, logo, icons and writing rules behind these mockups, and the problems with the Release 1 dashboard that they fix, are on [[Brand Identity]] (full proposal: [`docs/design/brand/`](https://github.com/powr-soen-490/powr/tree/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/brand)).

## Design foundations

PDFs in the repository:
* [Design foundations](https://github.com/powr-soen-490/powr/blob/master/docs/design/foundations/POWR_Design_foundations.pdf): colours, typography, spacing
* [Data components](https://github.com/powr-soen-490/powr/blob/master/docs/design/foundations/POWR_Data_Components.pdf): cards, tables, charts
* [Interactive components](https://github.com/powr-soen-490/powr/blob/master/docs/design/foundations/POWR_Interactive_Components.pdf): buttons, inputs, alerts

Design principles, from the [[Personas]] and the [[Diversity statement]]:
* **Fast to scan in a busy kitchen:** colour-coded stock alerts, large numbers, little text.
* **The manager stays in control:** every recommended quantity can be edited before an order is approved.
* **Tablet-friendly:** large touch targets, high contrast for kitchen lighting.

## Pages: sketch → hi-fi

| Page | User story | Sketches | Hi-fi page (code) |
|---|---|---|---|
| Dashboard (home) | [#119](https://github.com/powr-soen-490/powr/issues/119) | [v1](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Dashboard_1.jpg), [v2](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Dashboard_2.jpg), [updated](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Dashboard_1_updated.jpg) | `frontend/src/pages/Home.tsx` |
| Recommended orders | [#121](https://github.com/powr-soen-490/powr/issues/121) | [v1](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Recommended_Orders_1.jpg), [v2](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Recommended_Orders_2.jpg), [by ingredient](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Recommended_Orders_by_ingredient.jpg), [by vendor](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Recommended_Orders_by_vendor.jpg) | `frontend/src/pages/RecommendedOrders.tsx` |
| Forecast | [#120](https://github.com/powr-soen-490/powr/issues/120) | [overview](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Forecast_Overview_1.jpg), [details](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Forecast_Details_1.jpg), [card](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Forecast_Card_1.jpg), [analytics](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Analytics_page.jpg) | `frontend/src/pages/Forecast.tsx` |
| Menu mapping | [#123](https://github.com/powr-soen-490/powr/issues/123) | [v1](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Menu_Mapping_1.png), [v2](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Menu_Mapping_2.png), [updated](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Menu_Mapping_1_Updated.jpg) | `frontend/src/pages/MenuMapping.tsx` |
| Inventory & vendors | [#124](https://github.com/powr-soen-490/powr/issues/124) | [v1](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Inventory_1.png), [v2](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Inventory_2.png), [updated](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Inventory_1_Updated.jpg) | `frontend/src/pages/Inventory.tsx` |
| Settings | [#122](https://github.com/powr-soen-490/powr/issues/122) | [v1](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Settings_1.jpg), [v2](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Settings_2.jpg), [v3](https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Settings_3.jpg) | `frontend/src/pages/Settings.tsx` |
| Sign up / log in | [#125](https://github.com/powr-soen-490/powr/issues/125) | — | `SignupPage.tsx`, `LoginPage.tsx` |
| Toast connection / sales import | U-S #3, U-S #4 | — | `ToastSettingsPage.tsx`, `SalesImport.tsx` |

### Example sketches

<p align="center">
  <img width="45%" alt="Dashboard sketch (updated)" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Dashboard_1_updated.jpg?raw=true" />
  <img width="45%" alt="Recommended orders by vendor sketch" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Recommended_Orders_by_vendor.jpg?raw=true" />
</p>
<p align="center">
  <img width="45%" alt="Menu mapping sketch (updated)" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Menu_Mapping_1_Updated.jpg?raw=true" />
  <img width="45%" alt="Inventory sketch (updated)" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Inventory_1_Updated.jpg?raw=true" />
</p>

## Stakeholder feedback and what it changes

From the Release 1 walkthrough with John (Nov 17, Meeting 7):

| Page | Feedback | Result |
|---|---|---|
| Dashboard | Liked the week/month/year filter on cost avoided | Approved, no change |
| Recommended orders | Wants to compare with previous weeks' orders: line total with +/- % from the last order, or a new column; notification when an ingredient's price drops | Planned for Release 2 (U-S #10, [#92](https://github.com/powr-soen-490/powr/issues/92)) |
| Forecast | Likes the idea | Approved |
| Menu mapping | The same ingredients are used across plates, so he wants sub-recipes for homemade items (feta, tzatziki) that act as ingredients; items like soda don't need mapping | Planned for U-S #5 (recipe builder) |
| Inventory & vendors | Clean layout | Approved |
| Settings | — | Approved |

From the first stakeholder meeting (Oct 13, Meeting 4): he asked for a marketplace page to browse local vendors and compare prices, which became U-S #9 ([#186](https://github.com/powr-soen-490/powr/issues/186)).

## Next: Dashboard v2

A design meeting on brand identity and UX ([#190](https://github.com/powr-soen-490/powr/issues/190)) comes before Dashboard v2 ([#191](https://github.com/powr-soen-490/powr/issues/191)), which replaces the mock data with real forecasts, recipes and orders.
