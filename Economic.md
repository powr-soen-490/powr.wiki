### Problem Statement & Economic Scale
Food waste in the food service sector is a major operational and financial drain:
* **Industry cost:** U.S. restaurants spend an estimated $162 billion a year on waste-related costs [1].
* **Volume:** sit-down restaurants produce roughly 5.76 million tons of food waste per year [1].
* **Over-ordering:** a large share of kitchen waste comes from ordering by habit and static order sheets, not from plate waste. This is the part powr targets: it forecasts what each dish will sell and turns it into ingredient orders.

### Measurable Impact (ROI for Restaurants)
* **High return:** every $1 a restaurant invests in reducing food waste returns about $14 in cost savings on average [2].
* **Thin margins:** independent restaurants typically keep 3–6% of sales as net profit, so every dollar of food not wasted goes straight to the bottom line, without needing more customers.
* **Shown in the app:** the Home page leads with the money saved, so the owner sees the value of powr every week.

### What powr is worth to one restaurant (worked example)
The numbers below are **assumptions**, written down so we can test them with our stakeholder and change them. They use Mykonos Grill as the example.

| # | Assumption | Value | Where it comes from |
|---|---|---|---|
| A | Annual sales | about $400,000 | Mykonos Grill has a little over $1M in Toast sales from April 2024 to November 2026 (about 2.6 years) |
| B | Food purchases as a share of sales | 30% | Typical full-service food cost (our mockups use 29%) |
| C | Purchased food wasted before it reaches a guest | 4–10% | Range commonly reported for restaurant pre-consumer waste [1] |
| D | Share of that waste powr can prevent | 25% | **Our hypothesis**, to measure during the pilot (ordered vs. used, on the Home page) |
| E | powr subscription | $49 per month ($588 per year) | **Our hypothesis**, not discussed with the stakeholder yet |

**Result:** food purchases A × B = $120,000 a year, of which C = $4,800 to $12,000 is wasted. Preventing D = 25% of it saves **$1,200 to $3,000 a year**. After the $588 subscription, the restaurant keeps **$612 to $2,412 a year**, and the subscription pays for itself if powr prevents at least **5–12%** of today's waste.

### Commercialization & Revenue Model
powr is planned as a B2B software-as-a-service (SaaS) subscription:
* **One flat price per location** (assumption E). A flat price is easy to understand for an independent owner; a tier by sales volume can come later if larger restaurants join.
* **No hardware and no setup fee:** powr runs on top of the restaurant's existing POS (Toast today, Square next), unlike camera-and-scale waste trackers.
* **Low cost to serve:** one restaurant costs us almost nothing to host. Our paid-tier estimate is about $17 per month for the backend and database together (see [[Budget]]), so **one paying restaurant covers the hosting**. Covering one part-time developer for maintenance (about 10 hours a month at $50/h = $500) needs about **11 paying restaurants**.

### Weaknesses of this model (what we still need to check)
* **D and E are guesses.** We have not measured how much waste powr prevents, and we have not asked the stakeholder what he would pay. Both are on the agenda for the next stakeholder meeting, and the "ordered vs. used" chart on Home is how we will measure D during the pilot.
* **POS access costs the restaurant money.** Mykonos Grill had to upgrade its Toast subscription to get API access. For other restaurants, this extra Toast cost adds to our price and could cancel the saving for small restaurants.
* **Competitors exist.** Inventory and ordering tools such as MarketMan and Restaurant365 already sell to restaurants. Their prices and features must be checked before we set ours; our difference is forecasting from sales with no inventory counting.
* **Savings depend on the forecast.** The first baselines have a 40% error (WAPE) on 10 dishes ([[Forecasting: Data Exploration and Baselines]]). If the XGBoost forecast is not clearly better, the recommended orders save less than in the example.
* **One restaurant is not a market.** All numbers come from one restaurant in Florida. A second pilot restaurant is the best way to test them.

### References
1. ReFED, "A Roadmap to Reduce U.S. Food Waste by 20 Percent," financial and environmental analysis of restaurant waste.
2. Champions 12.3, "The Business Case for Reducing Food Loss and Waste: Restaurants," World Resources Institute.
