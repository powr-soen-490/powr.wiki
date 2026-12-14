## Legal Documentation & Agreements
* **Software License:** [MIT License (Root Repo)](https://github.com/powr-soen-490/powr/blob/master/LICENSE) — Selected to assign IP/copyright to the POWR Contributors while waiving all developer liability for software defects or ordering miscalculations.
* **Concordia IP Opt-Out:** Not required. The course structure document states that the IP opt-out does not need to be included when the project uses the MIT License, which POWR does (see above). Our stakeholder is external to Concordia, so the MIT License alone lets the team and the stakeholder use the software freely.
* **Stakeholder Agreement:** [Signed Stakeholder Responsibilities and Liability Limitation agreement - Mr. John Kavadas, Mykonos Grill LLC](https://github.com/powr-soen-490/powr/blob/master/docs/legal/stakeholder-agreement-signed.pdf) — Contains the required liability limitation clause protecting the student development team.
* **Non-Disclosure Agreement (NDA):** N/A — No proprietary NDA was required beyond standard stakeholder developer credential access.

---

## Ethical & Industry Considerations

* **Workforce & Job Impact:**  
  POWR is built as a decision-support tool, not an automated replacement for kitchen staff. It aims to eliminate tedious manual calculation spreadsheets, allowing kitchen managers and chefs to spend less time on logistics and more time on culinary quality and kitchen execution.

* **Environmental & Waste Impact:**  
  Food waste in sit-down restaurants contributes millions of tons of waste annually. POWR creates a measurable positive environmental footprint by cutting restaurant food waste at the source (preventive ordering) rather than relying on reactive disposal auditing.

* **Algorithmic Fairness & Small Business Equity:**  
  Major hospitality chains can afford custom hardware or expensive enterprise suites. POWR provides an equitable, software-only SaaS alternative tailored to single-location and fast-casual restaurants that operate on thin profit margins.

* **Non-discrimination and minority groups:**  
  POWR makes no decisions about people: it forecasts dish and ingredient quantities from sales history, and it stores no customer data, so it cannot profile or treat customers or staff differently. The main equity risks are in who can use it: kitchen staff with limited English or limited digital literacy, and restaurants serving cuisines whose ingredients and units don't fit a standard catalogue. We address these with a low-text, visual interface, planned English and French localization, and restaurant-defined ingredients and units in the recipe builder (see [[Diversity statement]]). Recommendations stay suggestions that the kitchen manager can always override.

* **Data Governance & API Terms of Service:**  
  POWR strictly abides by third-party POS developer terms (Toast, Square, Clover, Lightspeed). The application handles POS data read-only scopes responsibly, isolates tenant restaurant data, and avoids scraping or unauthorized API reverse engineering.

## Ethical risks the stakeholder hasn't raised
Our stakeholder asked about cost, ease of use and his own data. These risks come from how powr works, and we track them ourselves. Each one says what powr does about it today and what is still to do.

| Risk | Who could be hurt | What powr does today | Still to do |
|---|---|---|---|
| **Wrong forecasts.** A forecast that is too high wastes food and money; one that is too low means dishes run out on a busy night and the kitchen is under pressure. Holidays, weather, events and menu changes are hard to predict. | The restaurant, its staff and its customers | powr never orders on its own: the kitchen manager reviews, changes and approves every order. The agreement says forecasts are suggestions (EULA section 7). Before the XGBoost model ships, it must beat the simple baselines measured in [#200](https://github.com/powr-soen-490/powr/pull/200) (WAPE, bias, MASE over 14 days). | Show the likely range and the past accuracy with real data (today Home shows mock numbers). Warn on days the model knows little about (holidays, a new dish). Fall back to the baseline when the model does worse. |
| **Keeping data too long.** Sales history is sensitive business information. Today it is kept until someone asks to delete it, even after the POS is disconnected. | The restaurant | Customer names, contact and card details are never stored: the import keeps only allowed fields, checked by a PII test ([#177](https://github.com/powr-soen-490/powr/pull/177)). The agreement says how long data is kept and promises deletion within 30 days of a request (EULA section 8). Deleting a restaurant deletes all its rows (`ON DELETE CASCADE`). | A "Delete my restaurant" button in Settings, so deletion doesn't depend on an email to the team. Decide how many years of sales forecasting really needs, then delete older data automatically. Delete every restaurant's data when the project ends. |
| **Trusting the numbers too much.** If the suggested order is usually right, staff may stop checking it, and lose the habit of judging stock themselves. | Kitchen managers | Every quantity can be edited before approval, and Home explains the reason for an alert (for example "81 eggs on Saturday, 35% more than usual"). | Show *why* each recommended quantity changed from last week, not only the number. |
| **A leaked Toast login.** Each restaurant's Toast login is saved in powr so imports can run. If one leaked, someone could read that restaurant's sales. | Each connected restaurant | Each restaurant's login is stored on its own row of `pos_connections` ([PR #246](https://github.com/powr-soen-490/powr/pull/246)), encrypted with AES-256-GCM, never shown again and never logged. A leak exposes one restaurant, not all of them. Toast is never called from CI. | Restaurants connected before #246 still share the old login, which was copied to each one. Ask each of them to reconnect with their own Toast login. |
| **Stale or unfair prices in the marketplace.** The catalogue is seeded from USDA Miami reference prices and curated vendors. An old price can make a vendor look more expensive than it is and steer orders away from it. | Restaurants and local vendors | Each price is stored with its source and date (`price_source`, `price_updated_at`, `reported_on`). | Show the price date next to every price, and let a vendor ask for a correction. |
| **Using powr to watch staff.** Data tied to a person could be used to judge employees. | Kitchen staff | powr stores no server or employee data from the POS. The only per-person record is who saved a recipe version. | Keep it that way: no per-employee metrics. |

## Jurist-in-Residence Attendance Plan
In accordance with course legal seminar requirements, team members are scheduled to attend the following Concordia Jurist-in-Residence lectures:
TO DO (must put your attendances)