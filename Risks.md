### Project Risks
One of the first, and primary existential risks, is Restricted Vendor and POS API Access. This is critical and can kill the project. This is because most point-of-sale platforms require enterprise partner certs or even a paid merchant account for write access, and also food distributors do not offer open public APIs. Without sales and inemization endpoints, the forecasting pipeline receives no data.

Secondly, there is a risk in having limited historical data, which results in a Cold-Start for our project. This is because newer establishments or small restos often have incomplete, short or noisy POS logs. Time-series forecasting models struggle without sufficient cyclical records (trends for the days of the week, holidays, seasons, etc.).

Another risk is onboarding friction (menu-to-ingredient mapping). Because manually mapping every single recipe into granular raw ingredients and unit ratios requires substantial upfront data entry, which creates an onboarding bottleneck where the kitchen managers might abandon the setup completely..

There is the risk under-ordering. Running out of preparations in a rush will cap sales and disrupt operations, which makes under-ordering much more damaging to a resto than if there was as light over order.

Finally, manager distrust of algorithmic recommendations. There is the possibility that a kitchen operator who is used to order by feel will completely ignore the automated purchase suggestions.

***

### Most Significant Risk & Attack Strategy
The main existential risk to POWR is API access constraints. If our integration pipeline cannot retrieve authenticated, real-world itemized sales data from a POS provider, the core engine cannot forecast demand or even generate purchasing orders.

#### This is how we attacked this risk first:
1. We partnered with our stakeholder (Mykonos Grill), who agreed to upgrade their Toast subscription to activate API access to their live Toast POS instance (with $1M+ in historical sales between 2024-2026). We only use read-only endpoints, so we never interfere with the restaurant's live operations.
2. We structured the ingestion client around standard OAuth schemas supporting Square's public sandbox (our primary testing platform) and Clover's to guarantee testability even if partner access stalls.
3. Decoupled Vendor APIs: This means that we eliminated third-party food vendor ordering dependencies. So the MVP generates recommended order sheets from static inventory lists instead of attempting automated external order placements.

### Evidence / Tracking:
* **Initial Investigation & Risk Attack Issue:** [#1 - Spike: POS Authentication & Ingestion Architecture (Risk Mitigation)](https://github.com/gabrielshufelt/powr/issues/1)
* **Pull Request / Code Prototype:** *[Pending — Iteration 1 implementation]*


