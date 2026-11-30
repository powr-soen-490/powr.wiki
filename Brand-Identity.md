This is the team's brand and UI proposal for the Dashboard v2 design meeting ([#190](https://github.com/powr-soen-490/powr/issues/190)). The hi-fi mockups apply it; the app doesn't use it yet. The full proposal, with the problem analysis, before/after pictures, icon comparison and mood board, is in the repository: [`docs/design/brand/POWR-UI-improvements-and-brand-identity.pdf`](https://github.com/powr-soen-490/powr/blob/5aa431aff9ea0c8d258ecb6730b8ca1c59755ae1/docs/design/brand/POWR-UI-improvements-and-brand-identity.pdf). The screens that apply it are on [[UX and Mockups]].

## Why we are changing the look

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

## Stakeholder feedback

From the Release 1 walkthrough with John (Mykonos Grill, Nov 17, 2026). Full notes: [[Meeting Minutes]], Meeting 7.

| Page | Feedback |
|---|---|
| Dashboard | Liked the week / month / year filter on cost avoided |
| Recommended orders | Show previous weeks' orders to compare price changes (e.g. line total +/- % from the previous order, or a new column) |
| Recommended orders | Notification when an ingredient goes down in price |
| Forecast | Likes the idea |
| Menu mapping | Create sub-recipes or sides as ingredients for homemade foods (e.g. feta, tzatziki), since the same ingredients are used in different plates |
| Menu mapping | Items like soda don't need to be mapped |
| Inventory & vendors | Nice, clean layout |

## Colours

From the team's mood board (Greek blue and cream with a touch of gold), plus a green for good news and a red for urgent, because blue and gold alone can't show danger.

| Colour | Hex | Where we use it |
|---|---|---|
| Prussian Blue | `#14233A` | Left menu, titles, body text |
| Parchment (cream) | `#FAF7F1` | Page background (cards stay white) |
| Steel Azure | `#2A4A9B` | Main buttons, links, chart bars |
| Honey Bronze (gold) | `#D9A94F` | Details only: active page line, badges, bars. **Never text on a light background**: it fails the readability check |
| Blue Slate (grey) | `#566174` | Secondary text, chart labels |
| Turf Green | `#2F6B3F` | Good news: synced, going up, waste avoided |
| Brick Red | `#A63A2B` | Urgent alerts, items running out |

**Readability check:** every text colour was checked against its background for contrast. All pairs pass except gold text, which is why gold is never used for text. Light and dark mode use the same colour tokens, so dark mode comes almost for free.

## Fonts
| Style | Font | Size / line height | Weight |
|---|---|---|---|
| Page title | Playfair Display | 28 px | 600 |
| Section title | Montserrat | 22 / 28 px | 600 |
| Card title | Montserrat | 18 / 24 px | 600 |
| KPI number | Montserrat | 34 / 40 px | 600 |
| Body | Montserrat | 15 / 22 px | 400 |
| Label | Montserrat | 14 px | 400 |
| Caption | Montserrat | 13 / 18 px | 400 |

## Logo
* The proposal kept the mood board's logo (the leaf inside the O) and dropped the wheat icon from the first AI mockup.
* The final Canva mockups use a newer logo: a chef's hat over the O, a small bar chart inside it, and a gold orbit. **The team should confirm which logo is final** and produce a clean SVG of it.

## Icons
Our Release 1 icons come from Lucide, the default icon set of shadcn/ui, which is a big reason the app looks "AI-made". The proposal compares Phosphor, Hugeicons, Tabler, Iconoir and Untitled UI, and recommends **Phosphor** (about 1,500 icons, soft shapes, a duotone style, MIT licence).

Rules: one icon library only; duotone in the menu and alert tiles, regular style elsewhere; 20 px in the menu and 18 px on cards; an icon only where it helps.

## Pictures
* No big photos inside the app; they take space from the numbers. One photo is fine on the login page.
* Ingredients get small, consistent pictures (Fluent Emoji proposed), with the first letter as a fallback.

## How we write
* State the fact and the number first: "Eggs run out Saturday", not "Inventory alert".
* Buttons say what they do: "Review orders", "Add to order".
* Kitchen words, not tech words.
* Units: Mykonos Grill is in Florida, where kitchens use pounds, so kg / lb is a setting (shown in the Settings mockup).

## Animation and states
* Allowed: alerts slide in softly, a finished alert slides away, KPI numbers count up once, chart bars grow once. Fast (0.15–0.3 s); only a fade if the user turned off motion.
* Screens still to design: loading (grey boxes shaped like each card, no spinner), POS sync failed (orange badge, "Last sync failed — Retry"), and a new restaurant with no data (a 3-step card instead of charts).

## Scope rule for every page
Every page must help one chain: **POS sales → recipes → ingredients used → forecast → suggested order → manager approves.** If a feature doesn't help this chain, it waits.

## Decisions proposed for the meeting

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

## Where the final mockups differ from the proposal
The Canva mockups came after this proposal and changed a few things. Record the final decision in [#190](https://github.com/powr-soen-490/powr/issues/190):
* **Logo:** chef's hat and bar chart instead of the leaf (see Logo above).
* **Menu:** "Inventory & vendors" is one page in the mockups; the proposal split it into two short items.
* **Home:** the money saved this month moved into a banner at the top, and "Eggs run out Saturday" is now the first alert.

## Next steps (from the proposal)
- [ ] Agree on the decisions above in the design meeting ([#190](https://github.com/powr-soen-490/powr/issues/190))
- [ ] Put all colours (light and dark) in one CSS file, e.g. `frontend/src/styles/tokens.css`
- [ ] Add the fonts: `@fontsource/montserrat`, `@fontsource/playfair-display`
- [ ] Replace `lucide-react` with `@phosphor-icons/react`
- [ ] Rebuild the left menu: logo, restaurant card, icons, badges
- [ ] Update the alerts, KPI cards and both charts like the mockups
- [ ] Add ingredient pictures (with the letter fallback)
- [ ] Add the loading, sync-error and empty screens
- [ ] Get an SVG version of the final logo
- [ ] Update U-S #16 ([#191](https://github.com/powr-soen-490/powr/issues/191)) with what was agreed
