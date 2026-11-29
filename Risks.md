### Project Risks

| # | Risk | Severity | Status | Code that attacks it |
|---|---|---|---|---|
| 1 | **Restricted POS API access:** no itemized sales data means no forecasts | Critical | Attacked | [#46 POSAdapter](https://github.com/powr-soen-490/powr/pull/139), [#48 credential vault](https://github.com/powr-soen-490/powr/issues/48), [#49 integrations page](https://github.com/powr-soen-490/powr/issues/49), [#105 ToastAdapter](https://github.com/powr-soen-490/powr/pull/147), [#106 recorded-response tests](https://github.com/powr-soen-490/powr/pull/153), [#117 Toast data audit](https://github.com/powr-soen-490/powr/issues/117) |
| 2 | **Cross-restaurant data leak** | High | Partly (POS credentials not yet scoped, see [[Security]]) | [#41 restaurant scoping](https://github.com/powr-soen-490/powr/pull/131), [#44 cross-restaurant integration tests](https://github.com/powr-soen-490/powr/pull/134) |
| 3 | **Leaked POS credentials** | High | Attacked | [#48 AES-256-GCM vault](https://github.com/powr-soen-490/powr/issues/48) |
| 4 | **Toast rate limits break the sync** | Medium | Attacked | [#106 backoff](https://github.com/powr-soen-490/powr/pull/153), [weekly windows with paging](https://github.com/powr-soen-490/powr/commit/6a50165) |
| 5 | **A bad deploy breaks the app for the stakeholder** | Medium | Attacked | [#100 staging CD](https://github.com/powr-soen-490/powr/pull/141), [#101 feature toggles](https://github.com/powr-soen-490/powr/pull/145) |
| 6 | **Vulnerable dependencies** | Medium | Attacked | [#140 dependency scanner](https://github.com/powr-soen-490/powr/pull/146) |
| 7 | **Cold start:** short or noisy sales history | High | Partly | Stakeholder history covers 2024–2026; [#117 Toast data audit](https://github.com/powr-soen-490/powr/issues/117). Forecasting model in Release 2 |
| 8 | **Onboarding friction** in menu-to-ingredient mapping | High | Partly | Clickable menu-mapping mockup with ingredient editor, to validate the flow with the stakeholder ([PR #133](https://github.com/powr-soen-490/powr/pull/133)). Implementation in Release 2 |
| 9 | **Under-ordering** during a rush | High | Not yet | Forecasting and recommended orders in Release 2 |
| 10 | **Manager distrust** of recommendations | Medium | Partly | Recommended orders are reviewed and approved by the manager before ordering ([hi-fi mockup](https://github.com/powr-soen-490/powr/commit/681b334)) |

**1. Restricted POS API access.** This is the main existential risk. Most POS platforms require partner certification or a paid merchant account for API access, and food distributors don't offer open public APIs. Without itemized sales endpoints, the forecasting pipeline receives no data.

**7. Cold start.** Newer or smaller restaurants often have short or noisy POS logs, and time-series models need enough cyclical history (days of the week, holidays, seasons).

**8. Onboarding friction.** Mapping every recipe into raw ingredients and unit ratios takes substantial upfront data entry, and kitchen managers may abandon the setup.

**9. Under-ordering.** Running out during a rush caps sales and disrupts service, which is far more damaging than a slight over-order.

**10. Manager distrust.** A kitchen manager used to ordering by feel may ignore automated purchase suggestions.

***

### Most Significant Risk & How We Attacked It
The main existential risk to POWR is POS API access. If we can't retrieve authenticated, real itemized sales data, the core engine can't forecast demand or generate purchase orders.

1. **Real data access.** Our stakeholder, Mykonos Grill, upgraded their Toast subscription to enable API access to their live instance (over $1M in sales history, 2024–2026). We use read-only endpoints only, so we never interfere with the restaurant's live operations.
2. **Secure connection.** Owners connect Toast from the integrations page ([#49](https://github.com/powr-soen-490/powr/issues/49)); credentials are encrypted at rest and the app detects when a token needs reconnecting ([#48](https://github.com/powr-soen-490/powr/issues/48)).
3. **Vendor-independent design.** All POS access goes through the `POSAdapter` interface ([PR #139](https://github.com/powr-soen-490/powr/pull/139)). `ToastAdapter` is the first implementation and fetches orders, menus and stock ([PR #147](https://github.com/powr-soen-490/powr/pull/147)); Square or Clover can be added as another adapter without touching the rest of the app.
4. **Testable without live access.** Toast is tested against a fake Toast server and recorded responses, so CI never depends on partner access ([834702a](https://github.com/powr-soen-490/powr/commit/834702a), [PR #153](https://github.com/powr-soen-490/powr/pull/153)).
5. **Decoupled vendor ordering.** The MVP generates recommended order sheets from inventory lists instead of placing orders with food vendors automatically.

### Evidence / Tracking
* **Initial investigation:** [#1 - Spike: POS Authentication & Ingestion Architecture (Risk Mitigation)](https://github.com/powr-soen-490/powr/issues/1)
* **Data validation:** [#117 - Toast Data Audit](https://github.com/powr-soen-490/powr/issues/117)
* **Implementation:** [PR #139](https://github.com/powr-soen-490/powr/pull/139), [#48](https://github.com/powr-soen-490/powr/issues/48), [#49](https://github.com/powr-soen-490/powr/issues/49), [PR #147](https://github.com/powr-soen-490/powr/pull/147), [PR #153](https://github.com/powr-soen-490/powr/pull/153)
