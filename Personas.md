### Persona 1: The Small Business Owner / Operator

* **Name:** John (Modeled after our primary stakeholder)
* **Archetype:** Independent Restaurant Owner & Operations Lead
* **Environment & Tech Literacy:** Operates in a fast-casual restaurant environment; highly comfortable with business analytics and Toast POS reports, but lacks time to configure complicated software suites.
* **Behaviors & Daily Habits:**
  * Analyzes weekly sales reports, gross margins, and food cost percentages.
  * Manages relationships with local suppliers and signs off on high-dollar purchase orders.
  * Looks for ways to cut operating expenses without impacting service quality or customer satisfaction.
* **Core Goals:**
  * Eliminate avoidable food waste costs to protect thin net margins.
  * Gain transparent, data-driven visibility into what the kitchen actually needs versus what is ordered.
  * Achieve a high return on investment without buying costly dedicated hardware.
* **Pain Points & Frustrations:**
  * Food waste directly eats away at restaurant profitability.
  * Enterprise solutions (such as hardware cameras/scales) are priced out of reach for single-location operators.
  * Software tools that require manual duplicate data entry across multiple disconnected platforms.
* **POWR Value Proposition:** Delivers an executive overview tracking predicted vs. actual orders, estimated cost avoided, and inventory metrics synced automatically from POS sales history.

<img width=100% alt="UX Persona #1" src="https://github.com/user-attachments/assets/ce8db7cf-ca1f-4a40-95ad-5e28c020ad06" />

---

### Persona 2: The Kitchen Manager / Head Cook

* **Name:** Marco
* **Archetype:** Back-of-House (BOH) Inventory & Operations Manager
* **Environment & Tech Literacy:** Fast-paced, high-pressure kitchen floor; interacts with technology quickly via tablets or smartphones; values speed, simplicity, and low cognitive overhead.
* **Behaviors & Daily Habits:**
  * Conducts periodic on-hand stock counts across walk-ins and dry storage.
  * Places weekly and bi-weekly supplier replenishment orders, traditionally relying on "gut feel" and static order sheets.
  * Plans daily ingredient prep according to expected rush volume.
* **Core Goals:**
  * Prevent stockouts of critical ingredients during high-volume rushes.
  * Cut down the manual time spent doing stock tallying and calculating unit conversions.
  * Receive clear, actionable order lists organized by vendor pack sizes and order minimums.
* **Pain Points & Frustrations:**
  * Under-ordering causes mid-rush kitchen panics and angry customers.
  * Cumbersome onboarding workflows that demand hours of recipe data entry.
  * Algorithmic tools that act as "black boxes" without allowing kitchen staff to override or adjust values.
* **POWR Value Proposition:** Generates near-term recommended purchase quantities respecting vendor minimums, offers a streamlined recipe-mapping interface, and ensures the kitchen manager retains final manual override control over every order.
<img width=100% alt="UX Persona #2" src="https://github.com/user-attachments/assets/8c2c9c47-c4c6-4fb9-b965-5af34d9de581" />

---

### Persona 3: The Café Owner on Square (not based on our stakeholder)

*Built from the target market in [[Economic]] and the Square pilot story ([U-S #31](https://github.com/powr-soen-490/powr/issues/45)), not from Mykonos Grill. We plan to validate it with at least one Square-based restaurant in Release 2.*

* **Name:** Amira
* **Archetype:** Owner of a small independent café-bistro (one location, about 12 seats, breakfast and lunch only)
* **Environment & Tech Literacy:** Uses Square POS on an iPad. No kitchen manager: she does the ordering herself after closing. Comfortable with apps, not with spreadsheets or reports.
* **Behaviors & Daily Habits:**
  * Orders from 2–3 local suppliers by text message, usually from memory.
  * Throws out unsold baked goods and dairy at the end of the day.
  * Has a small menu (about 25 items) that changes with the season.
* **Core Goals:**
  * Spend less than 10 minutes a day on ordering.
  * Cut daily waste of perishables (milk, pastries, fresh produce).
  * Know before the weekend how much to order for the Saturday rush.
* **Pain Points & Frustrations:**
  * No time for a long setup: mapping every recipe up front would stop her from using the tool.
  * Most inventory tools are built for Toast or for chains.
  * A forecast she can't understand ("why 14 litres of milk?") won't be trusted.
* **POWR Value Proposition:** Connects to Square in a few clicks, lets her map only her top-selling items first, and gives a short order list per supplier with the reason behind each quantity.
* **What this persona changes:** it supports the Square adapter (U-S #31), mapping the highest-revenue items first (the coverage endpoint in U-S #5), and explaining each recommendation (epic #13, Trust & explainability).
<img width=100% alt="UX Persona #3" src="https://github.com/user-attachments/assets/11ec7521-8742-4304-9637-6bc502c00524" />


