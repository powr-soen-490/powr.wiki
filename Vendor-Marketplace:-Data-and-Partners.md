### Spike for #185: Vendor Marketplace Data & Partners

### Goal
Determine where powr's vendor marketplace (#186) and supplier/pack data (#67) will source vendors, products, and prices for a Florida restaurant (Mykonos Grill), and establish how vendor pack descriptions map to powr's base ingredient units.

### Source Comparison

| Source | Data Available | Cost & Access Terms | Coverage Near Mykonos Grill (FL) | Legal / Scraping Limits | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **USDA Market News (MARS) API** | Wholesale produce terminal prices (e.g., Miami/Tampa). | Free, public API key. | Good for produce benchmarks; no dry goods/dairy/meat. | Public domain; no scraping needed. | **Use as optional reference price benchmark only** (not vendor quotes). |
| **USDA Local Food Directories** | Local farms & food hubs selling to restaurants. | Free, public API. | Sparse for broadline/specialty restaurant items (feta, olive oil). | Public domain. | **Defer** — insufficient catalog depth for core menu items. |
| **Broadline Distributors (Sysco, US Foods)** | Full catalogs, pack sizes, contract pricing. | Gated behind enterprise partner agreements / NDAs. | High (primary restaurant suppliers). | Strict ToS; scraping prohibited. | **Defer** — partner onboarding exceeds capstone timeline. |
| **Ordering Platforms (Choco, Cut+Dry, BlueCart, Rekki, Pepper, Notch)** | Multi-vendor catalogs & order routing. | No public restaurant-side APIs; requires BD partnership. | Moderate to high. | Strict ToS; no public access. | **Defer** — no self-serve API access. |
| **Google Maps / Places API + Curated Seed** | Local Florida wholesalers (name, address, phone, delivery area). | Pay-as-you-go Places API (within free tier for seeding). | High for local/regional wholesalers. | Places API ToS allows caching place IDs/metadata within limits; no scraping of third-party sites. | **Use for vendor discovery + curated/CSV-seeded marketplace.** |

### Team Decision & Tradeoffs
- **Release 2 Baseline:** We will seed the marketplace with **curated local Florida vendors** (discovered via Places/manual research) and allow restaurants to **import/maintain their own vendor catalogs via CSV and UI** (`#67`).
- **Price Benchmarks:** **USDA MARS API** can be layered in as an optional reference-price indicator for produce, without blocking vendor onboarding.
- **Unit Matching:** Vendor pack strings (e.g., `"Case of 6 x 1 kg"`, `"2 kg tub"`) are normalized at entry/CSV-import time into the ingredient's base unit (`pack_size_base_unit` in `g`, `mL`, or `each`) in `vendor_items`, rather than relying on fragile runtime NLP parsing.
- **Tradeoff:** Curated + CSV-imported catalogs require manual/CSV maintenance instead of live distributor price feeds, but this unblocks Release 2 (`#67` and `#186`) immediately with zero external API/NDA dependencies and aligns with Spike #1 (order-sheet generation rather than automated ordering).