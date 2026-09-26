## Project Risks
One of the first risks, and main ones, is Restricted Vendor and POS API Access. This is critical and can kill the project. This is because most point-of-sale platforms require enterprise partner certs or even a paid merchant account for write access, and also food distributors do not offer open public APIs. Without sales and inemization endpoints, the forecasting pipeline receives no data.

Secondly, there is a risk in having limited historical data, which results in a Cold-Start for our project. This is because newer establishments or small restos often have incomplete, short or noisy POS logs. Time-series forecasting models struggle without sufficient cyclical records (trends for the days of the week, holidays, seasons, etc.).

Another risk is onboarding friction (menu-to-ingredient mapping). Because manually mapping every single recipe into granular raw ingredients and unit ratios requires substantial upfront data entry, which creates an onboarding bottleneck where the kitchen managers might abandon the setup completely..

There is the risk under-ordering. Running out of preparations in a rush will cap sales and disrupt operations, which makes under-ordering much more damaging to a resto than if there was as light over order.

Finally, manager distrust of algorithmic recommendations. There is the possibility that a kitchen operator who is used to order by feel will completely ignore the automated purchase suggestions.