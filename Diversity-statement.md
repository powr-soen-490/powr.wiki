This statement says who powr is for, which barriers it could create for them, and what we do about it. Each point says whether it is **done** (with a link to the code) or **planned**.

### 1. Economic equity for independent restaurants
Large chains reduce waste with expensive camera-and-scale systems or custom enterprise software. Independent, single-location restaurants run on 3–6% net margins and can't pay for hardware or consultants. powr is software only, runs on the POS the restaurant already has, and costs about $49 a month in our model ([[Economic]]).

* **Done:** no hardware; the app runs in a browser on the free tiers of our hosting, so the cost to serve one restaurant stays close to zero ([[Budget]]).
* **Done:** vendors and their products can be imported from a CSV file or typed in ([PR #203](https://github.com/powr-soen-490/powr/pull/203)), so a restaurant doesn't need a paid distributor integration to use powr ([[Vendor Marketplace: Data and Partners]]).
* **Known barrier:** API access to Toast required our stakeholder to upgrade his Toast subscription. This cost falls on the restaurant and hurts the smallest ones most. Supporting Square ([U-S #31](https://github.com/powr-soen-490/powr/issues/45)) gives restaurants a second option.

### 2. People with different levels of digital literacy and language
Kitchen staff differ in age, language and comfort with software. At Mykonos Grill, the owner is the only user for now (he told us so on Nov 30), but the people who prepare and receive orders will see what powr suggests.

* **Done:** pictures instead of text where possible: menu item pictures, ingredient pictures and the restaurant photo ([PR #206](https://github.com/powr-soen-490/powr/pull/206)).
* **Done:** plain kitchen words, not technical ones ("Eggs run out Saturday", not "Inventory alert"), and buttons that say what they do ([[Brand Identity]], "How we write").
* **Done:** the owner stays in control. On the Recommended Orders page, every quantity can be changed (and reset to the suggestion) before the order is approved, and nothing is ordered automatically.
* **Planned:** a kg/lb setting, since Florida kitchens use pounds (shown in the Settings mockup).
* **Planned, to confirm with the stakeholder:** a Spanish version of the interface. Many South Florida kitchen teams speak Spanish, but our only user today reads English, so we will ask before building it.

### 3. Accessibility
* **Done:** a light and a dark theme, and an automated test that checks 32 text/background colour pairs against the WCAG 2.1 AA contrast ratio (4.5:1) in both themes ([PR #206](https://github.com/powr-soen-490/powr/pull/206), `frontend/src/styles/tokens.test.ts`). Kitchens and offices have very different lighting.
* **Done:** gold, our accent colour, is never used for text because it fails the contrast check ([[Brand Identity]]).
* **Planned:** a keyboard-only and screen-reader check of every page, and larger touch targets for tablets, with the loading states in [#193](https://github.com/powr-soen-490/powr/issues/193).

### 4. Our team
Our team of 11 students splits the work by area (backend, POS, frontend, machine learning, documentation), and every pull request is reviewed by at least one teammate before it is merged. Meeting minutes record the decisions so members who miss a meeting can still take part ([[Meeting Minutes]]), and each member's work is credited by name in every release.
