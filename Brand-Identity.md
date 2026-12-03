This page is powr's brand: the logo, colours, font, icons and writing rules the app uses.

* **Today (Dashboard v3, Iteration 6):** the new lowercase **powr** brand in forest green, mint and cream, with Inter. It is shared by the landing page, the login and the dashboard. See [Dashboard v3: our brand today](#dashboard-v3-our-brand-today) below.
* **Before (Dashboard v2, Iteration 5):** the Greek-inspired proposal (Prussian blue, gold, Playfair Display) from the design meeting ([#190](https://github.com/powr-soen-490/powr/issues/190)). It is kept further down the page, in [Dashboard v2: the first brand proposal](#dashboard-v2-the-first-brand-proposal-iteration-5), so we can see how the brand evolved.

The screens that use the brand are on [[UX and Mockups]].

## Dashboard v3: our brand today

### Why we changed it

After building Dashboard v2, we carefully reviewed it as a team and found it had too much of a Greek vibe: the meander borders, the serif headings, and the navy and gold colours. It looked like a Greek restaurant's website, not a tool for any kitchen, and it didn't match what we want powr to feel like: **simple, fresh and focused on the kitchen**.

At the same time we designed a new idea, the public **landing page** ([#230](https://github.com/powr-soen-490/powr/issues/230)), which tells restaurants what powr is, how it works and who we are. It was designed with a new, lighter brand. Keeping the old one in the app would have made the landing page and the dashboard look like two different products, so we decided to improve our brand everywhere, starting with the logo.

The work is U-S #32 Dashboard v3 ([#238](https://github.com/powr-soen-490/powr/issues/238)), with the tasks [#241](https://github.com/powr-soen-490/powr/issues/241) (UI/UX) and [#240](https://github.com/powr-soen-490/powr/issues/240) (animations).

### What changed from Dashboard v2

| | Dashboard v2 (Iteration 5) | Dashboard v3 (Iteration 6) | Why |
|---|---|---|---|
| Logo | Uppercase POWR, chef's hat over the O, gold orbit | Lowercase **powr**, a chef's hat on the P | Simpler, friendlier, readable at any size |
| App icon | None | The P on its own, also used as the loader | One recognisable mark in the browser tab and on a phone |
| Main colour | Prussian blue `#14233A` and gold `#D9A94F` | Forest green `#004736`, mint `#9FD8BE` and cream `#F7F4EC` | Fresh and food-related, not tied to one cuisine |
| Fonts | Playfair Display (serif titles) and Montserrat | **Inter** only | One modern, very readable font, like the landing page |
| Menu | Dark navy menu with a gold line on the active page | Light cream menu, the active page in a white card | Lighter, less heavy on the eyes |
| Decoration | Greek-key (meander) borders | None | The data is the decoration |
| Dark theme | Navy | Deep green | Matches the new brand; still WCAG AA |
| Landing page | Didn't exist | Same brand as the app | The website, the login and the dashboard look like one product |

### Logo

| Logo | App icon |
|---|---|
| <img width="260" alt="powr logo" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/frontend/src/assets/brand/powr-wordmark-green.png?raw=true" /> | <img width="110" alt="powr P icon" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/frontend/src/assets/brand/powr-p-green.png?raw=true" /> |

* Always written in lowercase: **powr**.
* Green logo on light backgrounds, white logo on the green ones (login, welcome screen).
* The P on its own is the browser tab icon, the phone home-screen icon and the loader (it fills up while a page loads).
* This answers the open question of the Dashboard v2 proposal ("the team should confirm which logo is final").

### Colours

| Colour | Light theme | Dark theme | Where we use it |
|---|---|---|---|
| Forest green | `#004736` | `#7FD1AA` | Logo, main buttons, links, the active page, dark green panels |
| Mint | `#9FD8BE` | | Details on the green panels and the loader |
| Cream | `#F7F4EC` (page) | `#0E1A16` (page) | Page background; cards stay white (`#FFFFFF`, dark `#15241F`) |
| Sidebar | `#F1EDE3` | `#0A1411` | The light menu |
| Text | `#17211C`, muted `#56635D` | `#EAF2EE`, muted `#9FB3AA` | Body text and secondary text |
| Accent green | `#2F8A62` | `#6CC59A` | Progress bars, busiest days, chart bars |
| Success | `#2F6B3F` | `#86CF9B` | Good news: synced, approved, going down in price |
| Warning | `#8A4F0A` | `#E9BC6A` | Things waiting on the user: "Waiting", "Due tomorrow" |
| Error | `#A63A2B` | `#F3A193` | Urgent alerts, price increases |

All colours live in one file, `frontend/src/styles/tokens.css`, with the light and dark values. **Readability check:** a test (`tokens.test.ts`) checks 37 text/background pairs in both themes against WCAG AA (4.5:1). There is no gold any more, so no colour is "decoration only".

### Font

One font, **Inter**, everywhere (bundled with `@fontsource/inter`). Numbers use tabular figures so columns of prices line up.

| Style | Size / line height | Weight |
|---|---|---|
| Page title | 36 / 44 px | 500 |
| Section title | 22 / 28 px | 600 |
| Card title | 18 / 24 px | 600 |
| Body | 15 / 22 px | 400 |
| Label | 14 px | 400 |
| Menu section | 12 px, uppercase | 600 |

### Icons

We kept **Phosphor** from Dashboard v2: duotone in the menu, the alerts and the cards; bold for small arrows; filled for status dots. One icon library only.

### Animation

Added in Iteration 6 ([#193](https://github.com/powr-soen-490/powr/issues/193), [#240](https://github.com/powr-soen-490/powr/issues/240)), using Motion:
* page changes fade and slide softly, cards and lists appear one after the other
* a welcome screen after login, with the powr logo
* the P loader and grey skeletons instead of blank areas while data loads
* a short "plugging in" animation when connecting Toast
* numbers count up once

Everything is short (under half a second) and turns off when the user's system asks for reduced motion.

### What we kept from Dashboard v2

The rules below came from the Dashboard v2 proposal and still apply:
* the scope rule: **POS sales → recipes → ingredients used → forecast → suggested order → manager approves**
* how we write: the fact and the number first, buttons that say what they do, kitchen words
* green for good news and red for urgent
* small ingredient pictures, no big food photos inside the app
* Phosphor icons and a light and dark theme

### Dashboard v3 screens

The full set of screenshots is on [[UX and Mockups]]. Two examples:

| Home | Home, dark theme |
|---|---|
| <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/03-home-light.png?raw=true"><img width="480" alt="Dashboard v3: Home" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/03-home-light.png?raw=true" /></a> | <a href="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/04-home-dark.png?raw=true"><img width="480" alt="Dashboard v3: Home, dark theme" src="https://github.com/powr-soen-490/powr/blob/840ee3b69e4b1e2d6ff8ba0cc6b12ae36d6c3ed7/docs/design/mockups/dashboard-v3/04-home-dark.png?raw=true" /></a> |

---

## Dashboard v2: the first brand proposal (Iteration 5)

> **Replaced in Iteration 6.** This was the team's brand and UI proposal for the Dashboard v2 design meeting ([#190](https://github.com/powr-soen-490/powr/issues/190)), built in Dashboard v2 ([PR #206](https://github.com/powr-soen-490/powr/pull/206)). Its colours, fonts and logo were replaced by Dashboard v3 above; its writing rules and scope rule still apply. It is kept here to show how the brand evolved.

The full proposal, with the problem analysis, before/after pictures, icon comparison and mood board, is in the repository: [`docs/design/brand/POWR-UI-improvements-and-brand-identity.pdf`](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/brand/POWR-UI-improvements-and-brand-identity.pdf).

### Why we changed the Release 1 look

The Release 1 dashboard works, but it looks plain and "made by AI". We want POWR to look like its own product and be readable in 5 seconds. We listed 9 problems with the Release 1 dashboard:

| # | Problem | Why it matters | Dashboard v2 |
|---|---|---|---|
| 1 | Text-only menu, no logo or icons | Looks unfinished; icons help people find pages | Dark blue menu with logo, icons, number badges, gold line on the active page |
| 2 | Restaurant picker floats above the title | Looks lost | Restaurant card at the top of the menu |
| 3 | "POS synced 2 h ago" hidden in small grey text | If sales data stops, the whole app is wrong | Clear "Toast POS · synced 2 h ago" badge with a green dot and "Sync now" |
| 4 | All 3 alerts look the same, no amount or due date | The manager can't see what is urgent | Colour tile per alert, an "Urgent" tag, the $ total and due date, a one-click action |
| 5 | 2 KPI cards show a trend, 2 don't | People can't tell if 91% or 29% is good | Same layout on every card, an "i" button, food cost shows its 28–32% target |
| 6 | Week / Month / Year buttons with no explanation | People don't know which numbers moved | "Last 30 days vs previous 30" next to the buttons |
| 7 | Bar chart with no scale and no message | People have to guess what it says | A kg scale and a headline: "Over-ordering is down 88% since Sep 14" |
| 8 | Over-ordered list sorted by kg, not clickable | Owners care about money lost | Sorted by $ lost, clickable |
| 9 | Empty space, plain white page | No personality | Warm cream background with white cards |

### Stakeholder feedback

From the Release 1 walkthrough with John (Mykonos Grill, Nov 17, 2026). Full notes: [[Meeting Minutes]], Meeting 7.

| Page | Feedback |
|---|---|
| Recommended orders | Show previous weeks' orders to compare price changes (e.g. line total +/- % from the previous order, or a new column) |
| Recommended orders | Notification when an ingredient goes down in price |
| Menu mapping | Create sub-recipes or sides as ingredients for homemade foods (e.g. feta, tzatziki), since the same ingredients are used in different plates |
| Menu mapping | Items like soda don't need to be mapped |

### Colours (v2)

From the team's mood board (Greek blue and cream with a touch of gold), plus a green for good news and a red for urgent, because blue and gold alone can't show danger.

| Colour | Hex | Where we used it |
|---|---|---|
| Prussian Blue | `#14233A` | Left menu, titles, body text |
| Parchment (cream) | `#FAF7F1` | Page background (cards stay white) |
| Steel Azure | `#2A4A9B` | Main buttons, links, chart bars |
| Honey Bronze (gold) | `#D9A94F` | Details only: active page line, badges, bars. **Never text on a light background**: it fails the readability check |
| Blue Slate (grey) | `#566174` | Secondary text, chart labels |
| Turf Green | `#2F6B3F` | Good news: synced, going up, waste avoided |
| Brick Red | `#A63A2B` | Urgent alerts, items running out |

**Readability check:** every text colour was checked against its background for contrast. All pairs pass except gold text, which is why gold is never used for text. Light and dark mode use the same colour tokens, so dark mode comes almost for free.

### Fonts (v2)
| Style | Font | Size / line height | Weight |
|---|---|---|---|
| Page title | Playfair Display | 28 px | 600 |
| Section title | Montserrat | 22 / 28 px | 600 |
| Card title | Montserrat | 18 / 24 px | 600 |
| KPI number | Montserrat | 34 / 40 px | 600 |
| Body | Montserrat | 15 / 22 px | 400 |
| Label | Montserrat | 14 px | 400 |
| Caption | Montserrat | 13 / 18 px | 400 |

### Logo (v2)
* The proposal kept the mood board's logo (the leaf inside the O) and dropped the wheat icon from the first AI mockup.
* The final Canva mockups used a newer logo: a chef's hat over the O, a small bar chart inside it, and a gold orbit.
* **Decided in Iteration 6:** neither. The new lowercase powr logo replaced both (see [Logo](#logo) above).

### Icons
Our Release 1 icons came from Lucide, the default icon set of shadcn/ui, which is a big reason the app looked "AI-made". The proposal compared Phosphor, Hugeicons, Tabler, Iconoir and Untitled UI, and recommended **Phosphor** (about 1,500 icons, soft shapes, a duotone style, MIT licence). **Still used in Dashboard v3.**

Rules: one icon library only; duotone in the menu and alert tiles, regular style elsewhere; 20 px in the menu and 18 px on cards; an icon only where it helps.

### Pictures
* No big photos inside the app; they take space from the numbers. One photo is fine on the login page.
* Ingredients get small, consistent pictures (Fluent Emoji proposed), with the first letter as a fallback.

### How we write
* State the fact and the number first: "Eggs run out Saturday", not "Inventory alert".
* Buttons say what they do: "Review orders", "Add to order".
* Kitchen words, not tech words.
* Units: Mykonos Grill is in Florida, where kitchens use pounds, so kg / lb is a setting (shown in the Settings mockup).

### Animation and states
* Allowed: alerts slide in softly, a finished alert slides away, KPI numbers count up once, chart bars grow once. Fast (0.15–0.3 s); only a fade if the user turned off motion.
* Screens still to design: loading (grey boxes shaped like each card, no spinner), POS sync failed (orange badge, "Last sync failed — Retry"), and a new restaurant with no data (a 3-step card instead of charts).
* **Iteration 6:** the animations and loading skeletons are built ([#193](https://github.com/powr-soen-490/powr/issues/193), [#240](https://github.com/powr-soen-490/powr/issues/240)); see [Animation](#animation) above.

### Scope rule for every page
Every page must help one chain: **POS sales → recipes → ingredients used → forecast → suggested order → manager approves.** If a feature doesn't help this chain, it waits.

### Decisions proposed for the meeting

| Idea | Proposed | Why |
|---|---|---|
| Brand colours, fonts, dark menu | In | Our own look, quick to build |
| Phosphor icons instead of Lucide | In | Removes the AI look; easy swap |
| Colour tiles and due dates on alerts | In | The manager sees what is urgent |
| Same bottom line on all KPI cards, "i" buttons | In | People trust numbers they can compare |
| Headline and scale on the bar chart | In | The chart makes its point by itself |
| Over-ordered list sorted by $, clickable | In | Owners care about money |
| Ingredient pictures | In | Free, consistent, small |
| POS sync badge and POS box in Settings | In | Everything depends on sales data |
| Dark mode | Later | Add after the light version works |
| Loading and empty screens | Later | Needed before demo day |
| Separate Analytics page | Later | Home and Forecast already show this |
| Separate mobile app | Out | Make the website work on phones instead |
| Big food photos in the app | Out | Take space from the data |
| Export PDF / CSV buttons | Out | Not built yet; don't show buttons that do nothing |
| Trend lines in Inventory | Out | Decoration; "days left" is more useful |

### Where the final mockups differed from the proposal
The Canva mockups came after this proposal and changed a few things:
* **Logo:** chef's hat and bar chart instead of the leaf (replaced again in Iteration 6).
* **Menu:** "Inventory & vendors" is one page in the mockups; the proposal split it into two short items.
* **Home:** the money saved this month moved into a banner at the top, and "Eggs run out Saturday" is now the first alert.

### Next steps (from the proposal)
- [x] Agree on the decisions above in the design meeting ([#190](https://github.com/powr-soen-490/powr/issues/190))
- [x] Put all colours (light and dark) in one CSS file: `frontend/src/styles/tokens.css`
- [x] Add the fonts (Montserrat and Playfair Display in v2; Inter in v3)
- [x] Replace `lucide-react` with `@phosphor-icons/react`
- [x] Rebuild the left menu: logo, restaurant card, icons, badges
- [ ] Update the alerts, KPI cards and both charts like the mockups (Home is redone in Dashboard v3, [#238](https://github.com/powr-soen-490/powr/issues/238))
- [x] Add ingredient pictures (with the letter fallback)
- [ ] Add the loading, sync-error and empty screens (loading screens and animations: [#193](https://github.com/powr-soen-490/powr/issues/193), [#240](https://github.com/powr-soen-490/powr/issues/240))
- [ ] Get an SVG version of the final logo (the new powr logo exists as PNG files for now)
- [ ] Update U-S #16 ([#191](https://github.com/powr-soen-490/powr/issues/191)) with what was agreed
