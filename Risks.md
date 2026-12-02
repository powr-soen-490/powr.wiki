### Project Risks

| # | Risk | Severity | Status | Code that attacks it |
|---|---|---|---|---|
| 1 | **Restricted POS API access:** no itemized sales data means no forecasts | Critical | Attacked | [#46 POSAdapter](https://github.com/powr-soen-490/powr/pull/139), [#48 credential vault](https://github.com/powr-soen-490/powr/issues/48), [#49 integrations page](https://github.com/powr-soen-490/powr/issues/49), [#105 ToastAdapter](https://github.com/powr-soen-490/powr/pull/147), [#106 recorded-response tests](https://github.com/powr-soen-490/powr/pull/153), [#117 Toast data audit](https://github.com/powr-soen-490/powr/issues/117) |
| 2 | **Cross-restaurant data leak** | High | Partly (POS credentials not yet scoped, see [[Security]]) | [#41 restaurant scoping](https://github.com/powr-soen-490/powr/pull/131), [#44 cross-restaurant integration tests](https://github.com/powr-soen-490/powr/pull/134) |
| 3 | **Leaked POS credentials** | High | Attacked | [#48 AES-256-GCM vault](https://github.com/powr-soen-490/powr/issues/48) |
| 4 | **Toast rate limits break the sync** | Medium | Attacked | [#106 backoff](https://github.com/powr-soen-490/powr/pull/153), [weekly windows with paging](https://github.com/powr-soen-490/powr/commit/6a50165) |
| 5 | **A bad deploy breaks the app for the stakeholder** | Medium | Attacked | [#100 staging CD](https://github.com/powr-soen-490/powr/pull/141), [#101 feature toggles](https://github.com/powr-soen-490/powr/pull/145) |
| 6 | **Vulnerable dependencies** | Medium | Attacked | [#140 dependency scanner](https://github.com/powr-soen-490/powr/pull/146) |
| 7 | **Cold start:** short or noisy sales history | High | Partly | Stakeholder history covers 2024–2026; [#117 Toast data audit](https://github.com/powr-soen-490/powr/issues/117); baselines tested on 2.6 years of sales for 10 dishes ([PR #200](https://github.com/powr-soen-490/powr/pull/200)). XGBoost in Iteration 6 |
| 8 | **Onboarding friction** in menu-to-ingredient mapping | High | Attacked | Recipe builder with unit conversion and versioned recipes ([PR #181](https://github.com/powr-soen-490/powr/pull/181)); Menu Mapping page with progress, To do / To check / Done filters and ingredient search ([PR #206](https://github.com/powr-soen-490/powr/pull/206)) |
| 9 | **Under-ordering** during a rush | High | Partly | Forecast baselines measured ([PR #200](https://github.com/powr-soen-490/powr/pull/200)); pack sizes and order rules per vendor ([PR #203](https://github.com/powr-soen-490/powr/pull/203)). Forecast (U-S #7) and recommended orders with safety stock (U-S #10) in Iterations 6–8 |
| 10 | **Manager distrust** of recommendations | Medium | Partly | Every quantity can be edited before approval, and the weekly price change is shown per pack ([PR #206](https://github.com/powr-soen-490/powr/pull/206)). A "why" per order line comes with U-S #10 |
| 11 | **Holidays cut Iteration 7** (Dec 16 – Jan 19), where the forecast, ingredient usage and vendors were planned | High | Attacked | Vendors (U-S #8) and the Dashboard v2 UI were done early in Iteration 5 ([PR #203](https://github.com/powr-soen-490/powr/pull/203), [PR #206](https://github.com/powr-soen-490/powr/pull/206)), so Iteration 7 has less to do |
| 12 | **Forecast not accurate enough** to save money | High | Partly | Baselines give the bar to beat: 40% WAPE ([[Forecasting: Data Exploration and Baselines]]); success criterion on [[Performance]] |
| 13 | **Building features the stakeholder doesn't need** | Medium | Attacked | Each story is confirmed with the stakeholder before it starts; on Nov 30 this dropped U-S #2 (multi-user), which he doesn't need |

**1. Restricted POS API access.** This is the main existential risk. Most POS platforms require partner certification or a paid merchant account for API access, and food distributors don't offer open public APIs. Without itemized sales endpoints, the forecasting pipeline receives no data.

**7. Cold start.** Newer or smaller restaurants often have short or noisy POS logs, and time-series models need enough cyclical history (days of the week, holidays, seasons).

**8. Onboarding friction.** Mapping every recipe into raw ingredients and unit ratios takes substantial upfront data entry, and kitchen managers may abandon the setup.

**9. Under-ordering.** Running out during a rush caps sales and disrupts service, which is far more damaging than a slight over-order.

**10. Manager distrust.** A kitchen manager used to ordering by feel may ignore automated purchase suggestions.

**11. Holidays.** Iteration 7 spans the winter break and finals, when most of the team works less. Anything late in the chain recipes → forecast → usage → orders delays the recommended orders of Release 2.

**12. Forecast accuracy.** If the forecast is not clearly better than a simple average, the recommended orders save less money than our economic model assumes ([[Economic]]).

**13. Unneeded features.** With one stakeholder, building what we assumed instead of what he needs wastes our limited time.

***

### Most Significant Risk & How We Attacked It
The main existential risk to POWR is POS API access. If we can't retrieve authenticated, real itemized sales data, the core engine can't forecast demand or generate purchase orders.

1. **Real data access.** Our stakeholder, Mykonos Grill, upgraded their Toast subscription to enable API access to their live instance (over $1M in sales history, 2024–2026). We use read-only endpoints only, so we never interfere with the restaurant's live operations.
2. **Secure connection.** Owners connect Toast from the integrations page ([#49](https://github.com/powr-soen-490/powr/issues/49)); credentials are encrypted at rest and the app detects when a token needs reconnecting ([#48](https://github.com/powr-soen-490/powr/issues/48)).
3. **Vendor-independent design.** All POS access goes through the `POSAdapter` interface ([PR #139](https://github.com/powr-soen-490/powr/pull/139)). `ToastAdapter` is the first implementation and fetches orders and menus ([PR #147](https://github.com/powr-soen-490/powr/pull/147); stock reading was removed in Iteration 5 since inventory was dropped); Square or Clover can be added as another adapter without touching the rest of the app.
4. **Testable without live access.** Toast is tested against a fake Toast server and recorded responses, so CI never depends on partner access ([834702a](https://github.com/powr-soen-490/powr/commit/834702a), [PR #153](https://github.com/powr-soen-490/powr/pull/153)).
5. **Decoupled vendor ordering.** The MVP generates recommended order sheets from inventory lists instead of placing orders with food vendors automatically.

### Evidence / Tracking
* **Initial investigation:** [#1 - Spike: POS Authentication & Ingestion Architecture (Risk Mitigation)](https://github.com/powr-soen-490/powr/issues/1)
* **Data validation:** [#117 - Toast Data Audit](https://github.com/powr-soen-490/powr/issues/117)
* **Implementation:** [PR #139](https://github.com/powr-soen-490/powr/pull/139), [#48](https://github.com/powr-soen-490/powr/issues/48), [#49](https://github.com/powr-soen-490/powr/issues/49), [PR #147](https://github.com/powr-soen-490/powr/pull/147), [PR #153](https://github.com/powr-soen-490/powr/pull/153)
