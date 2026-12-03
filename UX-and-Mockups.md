This page shows how the dashboard was designed and how it evolved: from requirements, to rough sketches, to design foundations, to the first clickable mockups (Dashboard v1, Release 1), and how stakeholder feedback and the Iteration 5 design work turned it into Dashboard v2. It also covers the mockups of the public landing page (U-S #19), designed in Iteration 6.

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
| 8. Design meeting | Brand identity and in/out/later decisions for Dashboard v2, from the Canva mockups and the stakeholder's feedback | Nov 19 (Iteration 5) | [#190](https://github.com/powr-soen-490/powr/issues/190), [[Brand Identity]], Meeting 8 in [[Meeting Minutes]] |
| 9. Dashboard v2 built | The redesign implemented in the app: brand on every page, accessible dark theme, no stock, price changes, pictures | Dec 1 (Iteration 5) | [#192](https://github.com/powr-soen-490/powr/issues/192), [PR #206](https://github.com/powr-soen-490/powr/pull/206) |
| 10. Landing page mockups | Mockups of the public page at `/`: competitor copy research, three design references, a Claude Design canvas built on the powr design system, exported to PNG | Dec 3 (Iteration 6) | [#230](https://github.com/powr-soen-490/powr/issues/230), [PR #235](https://github.com/powr-soen-490/powr/pull/235), [below](#landing-page-mockups-u-s-19) |

The hi-fi mockups are React components rather than static images, so the stakeholder can click through them on staging: https://powr-rho.vercel.app

## Dashboard v1: the first mockups (Release 1)

The first clickable version of every page (step 5), built in React with mock data and walked through with the stakeholder at the Release 1 sign-off (Nov 17). Click a screen to see it full size.

| What it proved | What it was missing |
|---|---|
| The page structure and navigation | Our own look: default icons and colours, text-only menu |
| What each page must show, from the personas and user stories | Real data: every number was mock data |
| The stakeholder approved every page | It still showed stock levels, which the stakeholder later dropped |

<table>
  <tr>
    <td width="50%" align="center">
      <b>Home</b><br>
      <a href="https://github.com/user-attachments/assets/b1ee9003-89ce-4c1e-af17-0c282f06aae8"><img alt="Dashboard v1: Home" src="https://github.com/user-attachments/assets/b1ee9003-89ce-4c1e-af17-0c282f06aae8" /></a><br>
      <sub>KPIs, alerts and sales trends, all from mock data</sub>
    </td>
    <td width="50%" align="center">
      <b>Recommended Orders</b><br>
      <a href="https://github.com/user-attachments/assets/20a16a4c-e98d-45a8-89f8-40ff2bf2bc36"><img alt="Dashboard v1: Recommended Orders" src="https://github.com/user-attachments/assets/20a16a4c-e98d-45a8-89f8-40ff2bf2bc36" /></a><br>
      <sub>One order per vendor, editable before approval</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Forecast</b><br>
      <a href="https://github.com/user-attachments/assets/340319d7-33f3-4dde-bbd6-6f35bdd43658"><img alt="Dashboard v1: Forecast" src="https://github.com/user-attachments/assets/340319d7-33f3-4dde-bbd6-6f35bdd43658" /></a><br>
      <sub>14-day demand compared with stock on hand</sub>
    </td>
    <td width="50%" align="center">
      <b>Menu Mapping</b><br>
      <a href="https://github.com/user-attachments/assets/8fc618fe-c0e5-49ec-b8bf-b8484c93722a"><img alt="Dashboard v1: Menu Mapping" src="https://github.com/user-attachments/assets/8fc618fe-c0e5-49ec-b8bf-b8484c93722a" /></a><br>
      <sub>Each dish mapped to its ingredients and modifiers</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Inventory & Vendors</b><br>
      <a href="https://github.com/user-attachments/assets/f83500f8-1d77-4f53-9c6b-82a0a652384f"><img alt="Dashboard v1: Inventory & Vendors" src="https://github.com/user-attachments/assets/f83500f8-1d77-4f53-9c6b-82a0a652384f" /></a><br>
      <sub>Stock levels and vendors (stock removed in v2)</sub>
    </td>
    <td width="50%" align="center">
      <b>Settings</b><br>
      <a href="https://github.com/user-attachments/assets/0e98a9ae-64a8-415c-b80f-7e95f66416aa"><img alt="Dashboard v1: Settings" src="https://github.com/user-attachments/assets/0e98a9ae-64a8-415c-b80f-7e95f66416aa" /></a><br>
      <sub>Restaurant, Toast connection and preferences</sub>
    </td>
  </tr>
</table>

## Iteration 5: how we improved it

In Iteration 5 (Nov 18 – Dec 1) we redesigned every screen in three steps:

1. **Hi-fi mockups in Canva** ([PR #195](https://github.com/powr-soen-490/powr/pull/195)): every screen redrawn with the POWR brand, real Mykonos Grill menu items and the Release 1 feedback (shown below).
2. **Design meeting** ([#190](https://github.com/powr-soen-490/powr/issues/190)): the team agreed on the brand identity and on what goes into Dashboard v2, recorded on [[Brand Identity]].
3. **Dashboard v2 built** ([PR #206](https://github.com/powr-soen-490/powr/pull/206), Daniel2534 and fuji2828): the design implemented in the app.

| What changed | Dashboard v1 (Release 1) | Dashboard v2 (Iteration 5) | Why |
|---|---|---|---|
| Look | Default colours and icons, text-only menu | POWR logo, brand colours, Montserrat and Playfair Display fonts, Phosphor icons, dark menu | Our own identity instead of a generic "template" look ([[Brand Identity]]) |
| POS status | Small grey text | Toast sync status in the menu | Everything depends on sales data, so the manager must see when it last synced |
| Stock | Stock on hand, "Below forecast" and "Out of stock" badges | Removed from every page; Forecast compares usage with last week | The stakeholder dropped inventory |
| Home | Generic greeting | Welcome banner with the restaurant's name and the user's first name, money saved first | Personal and shows the value first |
| Recommended Orders | Quantities and totals only | Weekly price change per pack (red ▲ up, green ▼ down, "—" with no price last week) | Stakeholder request at the Release 1 sign-off |
| Pictures | None | Menu item pictures, ingredient pictures (catalog or drag-and-drop), restaurant photo in the menu | Easier to scan; requested in the design meeting |
| Accessibility | Light theme only | Light and dark theme; a test checks 32 text/background pairs for WCAG AA contrast (4.5:1) in both | Kitchens and offices have very different lighting |
| Menu Mapping | Mock data | Restyled on the real recipe builder (U-S #5): progress card, To do / To check / Done filters | Built on real data from [PR #181](https://github.com/powr-soen-490/powr/pull/181) |

### Dashboard v2 in the app (Dec 1)

Click a screen to see it full size.

| Home | Recommended Orders |
|---|---|
| <a href="https://github.com/user-attachments/assets/616b95e2-ae91-44d4-8024-038dd8e1353f"><img width="1440" alt="Dashboard v2: Home" src="https://github.com/user-attachments/assets/616b95e2-ae91-44d4-8024-038dd8e1353f" /></a> | <a href="https://github.com/user-attachments/assets/508914cf-4ed8-4c26-9f16-0a3ae7ee3330"><img width="1440" alt="Dashboard v2: Recommended Orders" src="https://github.com/user-attachments/assets/508914cf-4ed8-4c26-9f16-0a3ae7ee3330" /></a> |

| Forecast | Menu Mapping |
|---|---|
| <a href="https://github.com/user-attachments/assets/1db93402-97c1-4719-a5fb-a67e61bcb300"><img width="1440" alt="Dashboard v2: Forecast" src="https://github.com/user-attachments/assets/1db93402-97c1-4719-a5fb-a67e61bcb300" /></a> | <a href="https://github.com/user-attachments/assets/c919b6a8-9550-43df-9cf7-e55fa0a81efa"><img width="1440" alt="Dashboard v2: Menu Mapping" src="https://github.com/user-attachments/assets/c919b6a8-9550-43df-9cf7-e55fa0a81efa" /></a> |

| Vendors | Settings |
|---|---|
| <a href="https://github.com/user-attachments/assets/83c8440d-7b77-4a2c-981c-393281763cda"><img width="1440" alt="Dashboard v2: Vendors" src="https://github.com/user-attachments/assets/83c8440d-7b77-4a2c-981c-393281763cda" /></a> | <a href="https://github.com/user-attachments/assets/926fd0ff-baf0-4801-a256-0dd837bcc672"><img width="1440" alt="Dashboard v2: Settings" src="https://github.com/user-attachments/assets/926fd0ff-baf0-4801-a256-0dd837bcc672" /></a> |

Before/after screenshots of every page are in [PR #206](https://github.com/powr-soen-490/powr/pull/206).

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
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/01-home.png"><img width="100%" alt="Home mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/01-home.png?raw=true" /></a>
</p>
<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/03-recommended-orders.png"><img width="49%" alt="Recommended orders mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/03-recommended-orders.png?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/04-forecast.png"><img width="49%" alt="Forecast mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/04-forecast.png?raw=true" /></a>
</p>
<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/05-inventory-and-vendors.png"><img width="49%" alt="Inventory and vendors mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/05-inventory-and-vendors.png?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/06-menu-mapping.png"><img width="49%" alt="Menu mapping mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/06-menu-mapping.png?raw=true" /></a>
</p>
<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/07-settings.png"><img width="49%" alt="Settings mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/07-settings.png?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/10-toast-connection.png"><img width="49%" alt="Toast connection mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/10-toast-connection.png?raw=true" /></a>
</p>
<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/08-login.png"><img width="49%" alt="Log in mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/08-login.png?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/09-sign-up.png"><img width="49%" alt="Sign up mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/09-sign-up.png?raw=true" /></a>
</p>

**How the Home page changed between the two Canva versions** (compare with the [earlier version](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/02-home-earlier-version.png)):
* **Savings first:** the money and food saved this month ($610, 42 kg) moved from two small metric cards into a large banner at the top, with the weekly over-ordering trend, so the value of POWR is the first thing the owner sees.
* **Running out ranked above everything else:** "Eggs run out Saturday" now comes before "orders to approve", because the stakeholder fears running out more than over-ordering (see [[Risks]] #9).
* **Concrete wording:** "Forecast needs 18 dozen more than you have" became "You have 60 eggs. The forecast needs 81 by Saturday night", and the action names the supplier ("Add to Costco order").
* **Navigation:** Inventory and Vendors merged into one page, Settings moved into the main menu, and the new POWR logo and Greek-key pattern replaced the placeholder brand.

After building Dashboard v2, the team decided the earlier version works better for Home (clearer "Needs attention" list and KPI cards), so Home is reworked in Iteration 6 (see [Next](#next)).

## Landing page mockups (U-S #19)

Mockups of the public landing page at `/` for U-S #19 ([#230](https://github.com/powr-soen-490/powr/issues/230)): one scroll that tells John what powr does so he can request access. They were designed on Dec 3 (Iteration 6) on a Claude Design canvas, with the **powr design system** (forest green `#004737`, Geist Light headlines, Inter body text, the chef's-hat wordmark), and added to the repository in [PR #235](https://github.com/powr-soen-490/powr/pull/235). Files: [`docs/design/mockups/landing-page/`](https://github.com/powr-soen-490/powr/tree/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page) (PNGs, the canvas source in `source/`, and `export_pngs.py` to export the PNGs again).

Note: the landing page uses the powr design system, not the Dashboard v2 colours and fonts on [[Brand Identity]] (Prussian blue, Montserrat). The team should decide whether the app follows.

### How we got there

| Step | What we did |
|---|---|
| Copy research | Studied the home pages of five food-waste tools: Winnow, Leanpath, Orbisk, KITRO and ClearCOGS. They lead with savings in short two-part headlines, open with a waste statistic, and most of them measure waste at the bin with cameras or scales. powr's angle is to stop waste earlier, at the order, from Toast data, with no hardware: hence the headline **"Stop food waste before it's ordered."** |
| References | Hero: "Hero Section 1" by Méschac Irung (21st.dev, Tailark): announcement pill, light centred headline, two buttons, a framed product screenshot that fades out, and a sticky top bar. From lapa.ninja: **Mill** (deep green bands on cream), **Sunday** (restaurant tech: a product shot plus one big number) and **REKKI** (ordering for chefs and suppliers: product cards with thin borders). |
| One sourced stat | 11% of U.S. restaurant and foodservice sales became surplus food in 2024, about $156 billion ([ReFED, foodservice fact sheet, 2024 data](https://refed.org/uploads/by-sector-foodservice-1.pdf)). Note that [[Economic]] still quotes ReFED's older $162B estimate. |
| No results claims | powr has not measured how much waste it prevents yet, so the page makes no savings or accuracy claims; the dashboard screenshot uses a made-up restaurant (Olive Street Kitchen) and mock Toast data, never Mykonos Grill's sales. |

### What the page shows

| Section | Content |
|---|---|
| Sticky top bar | Logo, Features, About, EN/FR toggle (placeholder until the French copy), Log in, Request access. Signed-in visitors see **Profile** (Dashboard, Log out) instead of Log in |
| Hero | "Stop food waste before it's ordered.", Request access and See how it works buttons, and the dashboard screenshot |
| The problem | "Most kitchens still order by habit." with the ReFED stat |
| How it works | 3 steps: Connect Toast, Map your recipes, Approve your orders |
| Features | 4 cards, Release 2 features only: 14-day dish forecast, Recipe builder, Recommended orders, Vendors and prices |
| About us | Mission, the SOEN 490 context, the team by role with GitHub handles, and a placeholder for John's quote (shown only with his written OK) |
| Request access | The U-S #20 form ([#231](https://github.com/powr-soen-490/powr/issues/231)): name, email, restaurant, city, POS (Toast or other), website and note (optional) |
| Footer | EULA, privacy, GitHub, powrcapstone@gmail.com, and "no third-party trackers, no cookie banner" |

Click a screen to see it full size.

| Desktop (1440 px) | Phone (390 px) |
|---|---|
| <a href="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/01-landing-page-desktop.png"><img width="480" alt="Landing page, desktop" src="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/01-landing-page-desktop.png?raw=true" /></a> | <a href="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/02-landing-page-mobile.png"><img width="220" alt="Landing page, phone" src="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/02-landing-page-mobile.png?raw=true" /></a> |

| Hero dashboard (mock Toast data) | Top bar, signed in |
|---|---|
| <a href="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/03-hero-dashboard.png"><img width="480" alt="Hero dashboard screenshot" src="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/03-hero-dashboard.png?raw=true" /></a> | <a href="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/04-top-bar-signed-in.png"><img width="480" alt="Top bar for a signed-in visitor" src="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/04-top-bar-signed-in.png?raw=true" /></a> |

**Open items:** John's written OK for his quote; the French copy; whether the signed-in top bar should still show "Request access" (#230 only swaps "Log in" for "Profile").
This page shows how the dashboard was designed and how it evolved: from requirements, to rough sketches, to design foundations, to the first clickable mockups (Dashboard v1, Release 1), and how stakeholder feedback and the Iteration 5 design work turned it into Dashboard v2. It also covers the mockups of the public landing page (U-S #19), designed in Iteration 6.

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
| 8. Design meeting | Brand identity and in/out/later decisions for Dashboard v2, from the Canva mockups and the stakeholder's feedback | Nov 19 (Iteration 5) | [#190](https://github.com/powr-soen-490/powr/issues/190), [[Brand Identity]], Meeting 8 in [[Meeting Minutes]] |
| 9. Dashboard v2 built | The redesign implemented in the app: brand on every page, accessible dark theme, no stock, price changes, pictures | Dec 1 (Iteration 5) | [#192](https://github.com/powr-soen-490/powr/issues/192), [PR #206](https://github.com/powr-soen-490/powr/pull/206) |
| 10. Landing page mockups | Mockups of the public page at `/`: competitor copy research, three design references, a Claude Design canvas built on the powr design system, exported to PNG | Dec 3 (Iteration 6) | [#230](https://github.com/powr-soen-490/powr/issues/230), [PR #235](https://github.com/powr-soen-490/powr/pull/235), [below](#landing-page-mockups-u-s-19) |

The hi-fi mockups are React components rather than static images, so the stakeholder can click through them on staging: https://powr-rho.vercel.app

## Dashboard v1: the first mockups (Release 1)

The first clickable version of every page (step 5), built in React with mock data and walked through with the stakeholder at the Release 1 sign-off (Nov 17). Click a screen to see it full size.

| What it proved | What it was missing |
|---|---|
| The page structure and navigation | Our own look: default icons and colours, text-only menu |
| What each page must show, from the personas and user stories | Real data: every number was mock data |
| The stakeholder approved every page | It still showed stock levels, which the stakeholder later dropped |

<table>
  <tr>
    <td width="50%" align="center">
      <b>Home</b><br>
      <a href="https://github.com/user-attachments/assets/b1ee9003-89ce-4c1e-af17-0c282f06aae8"><img alt="Dashboard v1: Home" src="https://github.com/user-attachments/assets/b1ee9003-89ce-4c1e-af17-0c282f06aae8" /></a><br>
      <sub>KPIs, alerts and sales trends, all from mock data</sub>
    </td>
    <td width="50%" align="center">
      <b>Recommended Orders</b><br>
      <a href="https://github.com/user-attachments/assets/20a16a4c-e98d-45a8-89f8-40ff2bf2bc36"><img alt="Dashboard v1: Recommended Orders" src="https://github.com/user-attachments/assets/20a16a4c-e98d-45a8-89f8-40ff2bf2bc36" /></a><br>
      <sub>One order per vendor, editable before approval</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Forecast</b><br>
      <a href="https://github.com/user-attachments/assets/340319d7-33f3-4dde-bbd6-6f35bdd43658"><img alt="Dashboard v1: Forecast" src="https://github.com/user-attachments/assets/340319d7-33f3-4dde-bbd6-6f35bdd43658" /></a><br>
      <sub>14-day demand compared with stock on hand</sub>
    </td>
    <td width="50%" align="center">
      <b>Menu Mapping</b><br>
      <a href="https://github.com/user-attachments/assets/8fc618fe-c0e5-49ec-b8bf-b8484c93722a"><img alt="Dashboard v1: Menu Mapping" src="https://github.com/user-attachments/assets/8fc618fe-c0e5-49ec-b8bf-b8484c93722a" /></a><br>
      <sub>Each dish mapped to its ingredients and modifiers</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Inventory & Vendors</b><br>
      <a href="https://github.com/user-attachments/assets/f83500f8-1d77-4f53-9c6b-82a0a652384f"><img alt="Dashboard v1: Inventory & Vendors" src="https://github.com/user-attachments/assets/f83500f8-1d77-4f53-9c6b-82a0a652384f" /></a><br>
      <sub>Stock levels and vendors (stock removed in v2)</sub>
    </td>
    <td width="50%" align="center">
      <b>Settings</b><br>
      <a href="https://github.com/user-attachments/assets/0e98a9ae-64a8-415c-b80f-7e95f66416aa"><img alt="Dashboard v1: Settings" src="https://github.com/user-attachments/assets/0e98a9ae-64a8-415c-b80f-7e95f66416aa" /></a><br>
      <sub>Restaurant, Toast connection and preferences</sub>
    </td>
  </tr>
</table>

## Iteration 5: how we improved it

In Iteration 5 (Nov 18 – Dec 1) we redesigned every screen in three steps:

1. **Hi-fi mockups in Canva** ([PR #195](https://github.com/powr-soen-490/powr/pull/195)): every screen redrawn with the POWR brand, real Mykonos Grill menu items and the Release 1 feedback (shown below).
2. **Design meeting** ([#190](https://github.com/powr-soen-490/powr/issues/190)): the team agreed on the brand identity and on what goes into Dashboard v2, recorded on [[Brand Identity]].
3. **Dashboard v2 built** ([PR #206](https://github.com/powr-soen-490/powr/pull/206), Daniel2534 and fuji2828): the design implemented in the app.

| What changed | Dashboard v1 (Release 1) | Dashboard v2 (Iteration 5) | Why |
|---|---|---|---|
| Look | Default colours and icons, text-only menu | POWR logo, brand colours, Montserrat and Playfair Display fonts, Phosphor icons, dark menu | Our own identity instead of a generic "template" look ([[Brand Identity]]) |
| POS status | Small grey text | Toast sync status in the menu | Everything depends on sales data, so the manager must see when it last synced |
| Stock | Stock on hand, "Below forecast" and "Out of stock" badges | Removed from every page; Forecast compares usage with last week | The stakeholder dropped inventory |
| Home | Generic greeting | Welcome banner with the restaurant's name and the user's first name, money saved first | Personal and shows the value first |
| Recommended Orders | Quantities and totals only | Weekly price change per pack (red ▲ up, green ▼ down, "—" with no price last week) | Stakeholder request at the Release 1 sign-off |
| Pictures | None | Menu item pictures, ingredient pictures (catalog or drag-and-drop), restaurant photo in the menu | Easier to scan; requested in the design meeting |
| Accessibility | Light theme only | Light and dark theme; a test checks 32 text/background pairs for WCAG AA contrast (4.5:1) in both | Kitchens and offices have very different lighting |
| Menu Mapping | Mock data | Restyled on the real recipe builder (U-S #5): progress card, To do / To check / Done filters | Built on real data from [PR #181](https://github.com/powr-soen-490/powr/pull/181) |

### Dashboard v2 in the app (Dec 1)

Click a screen to see it full size.

| Home | Recommended Orders |
|---|---|
| <a href="https://github.com/user-attachments/assets/616b95e2-ae91-44d4-8024-038dd8e1353f"><img width="1440" alt="Dashboard v2: Home" src="https://github.com/user-attachments/assets/616b95e2-ae91-44d4-8024-038dd8e1353f" /></a> | <a href="https://github.com/user-attachments/assets/508914cf-4ed8-4c26-9f16-0a3ae7ee3330"><img width="1440" alt="Dashboard v2: Recommended Orders" src="https://github.com/user-attachments/assets/508914cf-4ed8-4c26-9f16-0a3ae7ee3330" /></a> |

| Forecast | Menu Mapping |
|---|---|
| <a href="https://github.com/user-attachments/assets/1db93402-97c1-4719-a5fb-a67e61bcb300"><img width="1440" alt="Dashboard v2: Forecast" src="https://github.com/user-attachments/assets/1db93402-97c1-4719-a5fb-a67e61bcb300" /></a> | <a href="https://github.com/user-attachments/assets/c919b6a8-9550-43df-9cf7-e55fa0a81efa"><img width="1440" alt="Dashboard v2: Menu Mapping" src="https://github.com/user-attachments/assets/c919b6a8-9550-43df-9cf7-e55fa0a81efa" /></a> |

| Vendors | Settings |
|---|---|
| <a href="https://github.com/user-attachments/assets/83c8440d-7b77-4a2c-981c-393281763cda"><img width="1440" alt="Dashboard v2: Vendors" src="https://github.com/user-attachments/assets/83c8440d-7b77-4a2c-981c-393281763cda" /></a> | <a href="https://github.com/user-attachments/assets/926fd0ff-baf0-4801-a256-0dd837bcc672"><img width="1440" alt="Dashboard v2: Settings" src="https://github.com/user-attachments/assets/926fd0ff-baf0-4801-a256-0dd837bcc672" /></a> |

Before/after screenshots of every page are in [PR #206](https://github.com/powr-soen-490/powr/pull/206).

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
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/01-home.png"><img width="100%" alt="Home mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/01-home.png?raw=true" /></a>
</p>
<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/03-recommended-orders.png"><img width="49%" alt="Recommended orders mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/03-recommended-orders.png?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/04-forecast.png"><img width="49%" alt="Forecast mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/04-forecast.png?raw=true" /></a>
</p>
<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/05-inventory-and-vendors.png"><img width="49%" alt="Inventory and vendors mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/05-inventory-and-vendors.png?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/06-menu-mapping.png"><img width="49%" alt="Menu mapping mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/06-menu-mapping.png?raw=true" /></a>
</p>
<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/07-settings.png"><img width="49%" alt="Settings mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/07-settings.png?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/10-toast-connection.png"><img width="49%" alt="Toast connection mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/10-toast-connection.png?raw=true" /></a>
</p>
<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/08-login.png"><img width="49%" alt="Log in mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/08-login.png?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/09-sign-up.png"><img width="49%" alt="Sign up mockup" src="https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/09-sign-up.png?raw=true" /></a>
</p>

**How the Home page changed between the two Canva versions** (compare with the [earlier version](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/mockups/02-home-earlier-version.png)):
* **Savings first:** the money and food saved this month ($610, 42 kg) moved from two small metric cards into a large banner at the top, with the weekly over-ordering trend, so the value of POWR is the first thing the owner sees.
* **Running out ranked above everything else:** "Eggs run out Saturday" now comes before "orders to approve", because the stakeholder fears running out more than over-ordering (see [[Risks]] #9).
* **Concrete wording:** "Forecast needs 18 dozen more than you have" became "You have 60 eggs. The forecast needs 81 by Saturday night", and the action names the supplier ("Add to Costco order").
* **Navigation:** Inventory and Vendors merged into one page, Settings moved into the main menu, and the new POWR logo and Greek-key pattern replaced the placeholder brand.

After building Dashboard v2, the team decided the earlier version works better for Home (clearer "Needs attention" list and KPI cards), so Home is reworked in Iteration 6 (see [Next](#next)).

## Landing page mockups (U-S #19)

Mockups of the public landing page at `/` for U-S #19 ([#230](https://github.com/powr-soen-490/powr/issues/230)): one scroll that tells John what powr does so he can request access. They were designed on Dec 3 (Iteration 6) on a Claude Design canvas, with the **powr design system** (forest green `#004737`, Geist Light headlines, Inter body text, the chef's-hat wordmark), and added to the repository in [PR #235](https://github.com/powr-soen-490/powr/pull/235). Files: [`docs/design/mockups/landing-page/`](https://github.com/powr-soen-490/powr/tree/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page) (PNGs, the canvas source in `source/`, and `export_pngs.py` to export the PNGs again).

Note: the landing page uses the powr design system, not the Dashboard v2 colours and fonts on [[Brand Identity]] (Prussian blue, Montserrat). The team decided that the app follows: see [Dashboard v3](#dashboard-v3-the-new-powr-brand-iteration-6) below.

### How we got there

| Step | What we did |
|---|---|
| Copy research | Studied the home pages of five food-waste tools: Winnow, Leanpath, Orbisk, KITRO and ClearCOGS. They lead with savings in short two-part headlines, open with a waste statistic, and most of them measure waste at the bin with cameras or scales. powr's angle is to stop waste earlier, at the order, from Toast data, with no hardware: hence the headline **"Stop food waste before it's ordered."** |
| References | Hero: "Hero Section 1" by Méschac Irung (21st.dev, Tailark): announcement pill, light centred headline, two buttons, a framed product screenshot that fades out, and a sticky top bar. From lapa.ninja: **Mill** (deep green bands on cream), **Sunday** (restaurant tech: a product shot plus one big number) and **REKKI** (ordering for chefs and suppliers: product cards with thin borders). |
| One sourced stat | 11% of U.S. restaurant and foodservice sales became surplus food in 2024, about $156 billion ([ReFED, foodservice fact sheet, 2024 data](https://refed.org/uploads/by-sector-foodservice-1.pdf)). Note that [[Economic]] still quotes ReFED's older $162B estimate. |
| No results claims | powr has not measured how much waste it prevents yet, so the page makes no savings or accuracy claims; the dashboard screenshot uses a made-up restaurant (Olive Street Kitchen) and mock Toast data, never Mykonos Grill's sales. |

### What the page shows

| Section | Content |
|---|---|
| Sticky top bar | Logo, Features, About, EN/FR toggle (placeholder until the French copy), Log in, Request access. Signed-in visitors see **Profile** (Dashboard, Log out) instead of Log in |
| Hero | "Stop food waste before it's ordered.", Request access and See how it works buttons, and the dashboard screenshot |
| The problem | "Most kitchens still order by habit." with the ReFED stat |
| How it works | 3 steps: Connect Toast, Map your recipes, Approve your orders |
| Features | 4 cards, Release 2 features only: 14-day dish forecast, Recipe builder, Recommended orders, Vendors and prices |
| About us | Mission, the SOEN 490 context, the team by role with GitHub handles, and a placeholder for John's quote (shown only with his written OK) |
| Request access | The U-S #20 form ([#231](https://github.com/powr-soen-490/powr/issues/231)): name, email, restaurant, city, POS (Toast or other), website and note (optional) |
| Footer | EULA, privacy, GitHub, powrcapstone@gmail.com, and "no third-party trackers, no cookie banner" |

Click a screen to see it full size.

| Desktop (1440 px) | Phone (390 px) |
|---|---|
| <a href="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/01-landing-page-desktop.png"><img width="480" alt="Landing page, desktop" src="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/01-landing-page-desktop.png?raw=true" /></a> | <a href="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/02-landing-page-mobile.png"><img width="220" alt="Landing page, phone" src="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/02-landing-page-mobile.png?raw=true" /></a> |

| Hero dashboard (mock Toast data) | Top bar, signed in |
|---|---|
| <a href="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/03-hero-dashboard.png"><img width="480" alt="Hero dashboard screenshot" src="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/03-hero-dashboard.png?raw=true" /></a> | <a href="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/04-top-bar-signed-in.png"><img width="480" alt="Top bar for a signed-in visitor" src="https://github.com/powr-soen-490/powr/blob/f03f444646e27b716fe9b6ce2759c16c21da5a7a/docs/design/mockups/landing-page/04-top-bar-signed-in.png?raw=true" /></a> |

**Open items:** John's written OK for his quote; the French copy; whether the signed-in top bar should still show "Request access" (#230 only swaps "Log in" for "Profile").

## Dashboard v3: the new powr brand (Iteration 6)

After carefully reviewing Dashboard v2 as a team, we found it had too much of a Greek vibe: the meander borders, the serif headings, and the navy and gold colours. It didn't match what we want powr to feel like: simple, fresh and focused on the kitchen. So we decided to improve our brand, starting with the logo:

* **A new logo:** a lowercase **powr** with a chef hat on the P. The P on its own is the app icon and fills up as the loader.
* **Green instead of navy and gold:** forest green, mint and cream, in light and in a dark green theme.
* **One modern font** (Inter) instead of the Greek-style serif.
* **A new idea, the landing page:** a public page that tells restaurants what powr is, how it works and who we are (About powr), with a form to request access ([#230](https://github.com/powr-soen-490/powr/issues/230), [#231](https://github.com/powr-soen-490/powr/issues/231)). It uses the same brand, so the landing page, the login and the dashboard now look like one app.

Dashboard v3 brings this brand to every page: U-S #32 ([#238](https://github.com/powr-soen-490/powr/issues/238)), with the tasks [#241](https://github.com/powr-soen-490/powr/issues/241) (UI/UX) and [#240](https://github.com/powr-soen-490/powr/issues/240) (animations).

| New logo | App icon |
|---|---|
| <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/frontend/src/assets/brand/powr-wordmark-green.png?raw=true"><img width="260" alt="powr logo" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/frontend/src/assets/brand/powr-wordmark-green.png?raw=true" /></a> | <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/frontend/src/assets/brand/powr-p-green.png?raw=true"><img width="110" alt="powr P icon" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/frontend/src/assets/brand/powr-p-green.png?raw=true" /></a> |

### The Home mockup we approved
Drawn before the new logo, so it still shows the old POWR logo; the layout and the green colours are the ones we built.

<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/01-home-mockup-approved.png?raw=true"><img width="85%" alt="Approved Home mockup" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/01-home-mockup-approved.png?raw=true" /></a>
</p>

### Dashboard v3
Click a screen to see it full size.

| Login | Home |
|---|---|
| <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/02-login.png?raw=true"><img width="480" alt="Dashboard v3: Login" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/02-login.png?raw=true" /></a> | <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/03-home-light.png?raw=true"><img width="480" alt="Dashboard v3: Home" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/03-home-light.png?raw=true" /></a> |

| Home, dark theme | Forecast |
|---|---|
| <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/04-home-dark.png?raw=true"><img width="480" alt="Dashboard v3: Home, dark theme" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/04-home-dark.png?raw=true" /></a> | <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/05-forecast.png?raw=true"><img width="480" alt="Dashboard v3: Forecast" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/05-forecast.png?raw=true" /></a> |

| Recommended Orders | Vendors |
|---|---|
| <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/06-recommended-orders.png?raw=true"><img width="480" alt="Dashboard v3: Recommended Orders" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/06-recommended-orders.png?raw=true" /></a> | <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/07-vendors.png?raw=true"><img width="480" alt="Dashboard v3: Vendors" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/07-vendors.png?raw=true" /></a> |

| Settings | |
|---|---|
| <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/08-settings.png?raw=true"><img width="480" alt="Dashboard v3: Settings" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/08-settings.png?raw=true" /></a> | |

## Brand identity

The colours, fonts, logo, icons and writing rules behind these mockups, and the problems with the Release 1 dashboard that they fix, are on [[Brand Identity]] (full proposal: [`docs/design/brand/`](https://github.com/powr-soen-490/powr/tree/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/brand)).

## Design foundations

PDFs in the repository:
* [Design foundations](https://github.com/powr-soen-490/powr/blob/master/docs/design/foundations/POWR_Design_foundations.pdf): colours, typography, spacing
* [Data components](https://github.com/powr-soen-490/powr/blob/master/docs/design/foundations/POWR_Data_Components.pdf): cards, tables, charts
* [Interactive components](https://github.com/powr-soen-490/powr/blob/master/docs/design/foundations/POWR_Interactive_Components.pdf): buttons, inputs, alerts

Design principles, from the [[Personas]] and the [[Diversity statement]]:
* **Fast to scan in a busy kitchen:** colour-coded alerts, large numbers, little text.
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
| Sign up / log in | [#125](https://github.com/powr-soen-490/powr/issues/125) | — | `Signup.tsx`, `Login.tsx` |
| Toast connection / sales import | U-S #3, U-S #4 | — | `ToastSettings.tsx`, `SalesImport.tsx` |

### Example sketches

<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Dashboard_1_updated.jpg"><img width="45%" alt="Dashboard sketch (updated)" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Dashboard_1_updated.jpg?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Recommended_Orders_by_vendor.jpg"><img width="45%" alt="Recommended orders by vendor sketch" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Recommended_Orders_by_vendor.jpg?raw=true" /></a>
</p>
<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Menu_Mapping_1_Updated.jpg"><img width="45%" alt="Menu mapping sketch (updated)" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Menu_Mapping_1_Updated.jpg?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Inventory_1_Updated.jpg"><img width="45%" alt="Inventory sketch (updated)" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Inventory_1_Updated.jpg?raw=true" /></a>
</p>

## Stakeholder feedback and what it changes

From the Release 1 walkthrough with John (Nov 17, Meeting 7):

| Page | Feedback | Result |
|---|---|---|
| Dashboard | Liked the week/month/year filter on cost avoided | Approved, no change |
| Recommended orders | Wants to compare with previous weeks' orders: line total with +/- % from the last order, or a new column; notification when an ingredient's price drops | **Done in Iteration 5:** weekly price change per pack ([PR #206](https://github.com/powr-soen-490/powr/pull/206)). The price-drop notification is still planned |
| Forecast | Likes the idea | Approved |
| Menu mapping | The same ingredients are used across plates, so he wants sub-recipes for homemade items (feta, tzatziki) that act as ingredients; items like soda don't need mapping | **Iteration 5:** the recipe builder (U-S #5, [PR #181](https://github.com/powr-soen-490/powr/pull/181)) and the restyled Menu Mapping page are done |
| Inventory & vendors | Clean layout | Approved. **Iteration 5:** stock removed after the stakeholder dropped inventory; the Vendors page now runs on real vendors, pack sizes and prices (U-S #8, [PR #203](https://github.com/powr-soen-490/powr/pull/203)) |
| Settings | — | Approved |

From the first stakeholder meeting (Oct 13, Meeting 4): he asked for a marketplace page to browse local vendors and compare prices, which became U-S #9 ([#186](https://github.com/powr-soen-490/powr/issues/186)); its first version is in review ([PR #207](https://github.com/powr-soen-490/powr/pull/207)).

## Next

### Iteration 6: a new Home page
The team prefers the **earlier Home mockup** below to the Home built in Dashboard v2, so in Iteration 6 we will rework Home to match it:

<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/master/docs/design/mockups/02-home-earlier-version.png"><img width="85%" alt="Home mockup chosen for Iteration 6" src="https://github.com/powr-soen-490/powr/blob/master/docs/design/mockups/02-home-earlier-version.png?raw=true" /></a>
</p>

* **"Needs attention" first:** one list of what to do today (orders to review with their due date, ingredients running out, unmapped dishes), each with its own button (Review orders, Add to order, Map items).
* **"How POWR is doing":** four KPI cards (waste avoided, cost avoided, forecast accuracy, food cost against its 28–32% target) with a Week / Month / Year filter, which the stakeholder liked at the Release 1 sign-off.
* **Two charts side by side:** ordered vs. actually used per week, and the most over-ordered ingredients sorted by money lost.
* **Toast sync status** at the top right, with a "Sync now" button.
* **Adapted to our decisions:** this mockup was drawn before the stakeholder dropped inventory, so we keep its layout but without stock. "Forecast needs 18 dozen more than you have in stock" becomes a message based on the forecast and the next delivery, the "Inventory" menu item and the "See all in Inventory" link are left out, and the alerts use the brand colours from [[Brand Identity]].

### Also planned
* **Loading states and micro-animations** ([#193](https://github.com/powr-soen-490/powr/issues/193)): skeletons instead of blank areas, and subtle animations that respect the system's reduced-motion setting. This closes U-S #16 ([#191](https://github.com/powr-soen-490/powr/issues/191)).
* **Landing page built from the mockups:** U-S #19 ([#230](https://github.com/powr-soen-490/powr/issues/230)) in English and French with react-i18next, and its request access form, U-S #20 ([#231](https://github.com/powr-soen-490/powr/issues/231)), before the post-Release 2 outreach.
* **Real data on every page:** Forecast and Recommended Orders still use sample data until the forecast (U-S #7), ingredient usage (U-S #6) and recommended orders (U-S #10) are built in Iterations 6 to 8.
* **Stakeholder review of Dashboard v2** at the next meeting, recorded in [[Meeting Minutes]].

## Brand identity

The colours, fonts, logo, icons and writing rules behind these mockups, and the problems with the Release 1 dashboard that they fix, are on [[Brand Identity]] (full proposal: [`docs/design/brand/`](https://github.com/powr-soen-490/powr/tree/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/brand)).

## Design foundations

PDFs in the repository:
* [Design foundations](https://github.com/powr-soen-490/powr/blob/master/docs/design/foundations/POWR_Design_foundations.pdf): colours, typography, spacing
* [Data components](https://github.com/powr-soen-490/powr/blob/master/docs/design/foundations/POWR_Data_Components.pdf): cards, tables, charts
* [Interactive components](https://github.com/powr-soen-490/powr/blob/master/docs/design/foundations/POWR_Interactive_Components.pdf): buttons, inputs, alerts

Design principles, from the [[Personas]] and the [[Diversity statement]]:
* **Fast to scan in a busy kitchen:** colour-coded alerts, large numbers, little text.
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
| Sign up / log in | [#125](https://github.com/powr-soen-490/powr/issues/125) | — | `Signup.tsx`, `Login.tsx` |
| Toast connection / sales import | U-S #3, U-S #4 | — | `ToastSettings.tsx`, `SalesImport.tsx` |

### Example sketches

<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Dashboard_1_updated.jpg"><img width="45%" alt="Dashboard sketch (updated)" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Dashboard_1_updated.jpg?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Recommended_Orders_by_vendor.jpg"><img width="45%" alt="Recommended orders by vendor sketch" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Recommended_Orders_by_vendor.jpg?raw=true" /></a>
</p>
<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Menu_Mapping_1_Updated.jpg"><img width="45%" alt="Menu mapping sketch (updated)" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Menu_Mapping_1_Updated.jpg?raw=true" /></a>
  <a href="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Inventory_1_Updated.jpg"><img width="45%" alt="Inventory sketch (updated)" src="https://github.com/powr-soen-490/powr/blob/7ed919485e751ca067920eb46ace4ff2f3fedb8e/docs/design/sketches/Inventory_1_Updated.jpg?raw=true" /></a>
</p>

## Stakeholder feedback and what it changes

From the Release 1 walkthrough with John (Nov 17, Meeting 7):

| Page | Feedback | Result |
|---|---|---|
| Dashboard | Liked the week/month/year filter on cost avoided | Approved, no change |
| Recommended orders | Wants to compare with previous weeks' orders: line total with +/- % from the last order, or a new column; notification when an ingredient's price drops | **Done in Iteration 5:** weekly price change per pack ([PR #206](https://github.com/powr-soen-490/powr/pull/206)). The price-drop notification is still planned |
| Forecast | Likes the idea | Approved |
| Menu mapping | The same ingredients are used across plates, so he wants sub-recipes for homemade items (feta, tzatziki) that act as ingredients; items like soda don't need mapping | **Iteration 5:** the recipe builder (U-S #5, [PR #181](https://github.com/powr-soen-490/powr/pull/181)) and the restyled Menu Mapping page are done |
| Inventory & vendors | Clean layout | Approved. **Iteration 5:** stock removed after the stakeholder dropped inventory; the Vendors page now runs on real vendors, pack sizes and prices (U-S #8, [PR #203](https://github.com/powr-soen-490/powr/pull/203)) |
| Settings | — | Approved |

From the first stakeholder meeting (Oct 13, Meeting 4): he asked for a marketplace page to browse local vendors and compare prices, which became U-S #9 ([#186](https://github.com/powr-soen-490/powr/issues/186)); its first version is in review ([PR #207](https://github.com/powr-soen-490/powr/pull/207)).

## Next

### Iteration 6: a new Home page
The team prefers the **earlier Home mockup** below to the Home built in Dashboard v2, so in Iteration 6 we will rework Home to match it:

<p align="center">
  <a href="https://github.com/powr-soen-490/powr/blob/master/docs/design/mockups/02-home-earlier-version.png"><img width="85%" alt="Home mockup chosen for Iteration 6" src="https://github.com/powr-soen-490/powr/blob/master/docs/design/mockups/02-home-earlier-version.png?raw=true" /></a>
</p>

* **"Needs attention" first:** one list of what to do today (orders to review with their due date, ingredients running out, unmapped dishes), each with its own button (Review orders, Add to order, Map items).
* **"How POWR is doing":** four KPI cards (waste avoided, cost avoided, forecast accuracy, food cost against its 28–32% target) with a Week / Month / Year filter, which the stakeholder liked at the Release 1 sign-off.
* **Two charts side by side:** ordered vs. actually used per week, and the most over-ordered ingredients sorted by money lost.
* **Toast sync status** at the top right, with a "Sync now" button.
* **Adapted to our decisions:** this mockup was drawn before the stakeholder dropped inventory, so we keep its layout but without stock. "Forecast needs 18 dozen more than you have in stock" becomes a message based on the forecast and the next delivery, the "Inventory" menu item and the "See all in Inventory" link are left out, and the alerts use the brand colours from [[Brand Identity]].

### Also planned
* **Loading states and micro-animations** ([#193](https://github.com/powr-soen-490/powr/issues/193)): skeletons instead of blank areas, and subtle animations that respect the system's reduced-motion setting. This closes U-S #16 ([#191](https://github.com/powr-soen-490/powr/issues/191)).
* **Landing page built from the mockups:** U-S #19 ([#230](https://github.com/powr-soen-490/powr/issues/230)) in English and French with react-i18next, and its request access form, U-S #20 ([#231](https://github.com/powr-soen-490/powr/issues/231)), before the post-Release 2 outreach.
* **Real data on every page:** Forecast and Recommended Orders still use sample data until the forecast (U-S #7), ingredient usage (U-S #6) and recommended orders (U-S #10) are built in Iterations 6 to 8.
* **Stakeholder review of Dashboard v2** at the next meeting, recorded in [[Meeting Minutes]].
