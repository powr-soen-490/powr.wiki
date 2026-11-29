This page summarizes every release and iteration: what we planned, what we delivered, our velocity, and what we changed afterwards. The official notes for each release and iteration are the **GitHub Releases** (as the course structure asks); this page summarizes them and links to each one.

## Releases and iterations

| | Dates | Status | Official notes | Tag |
|---|---|---|---|---|
| **Release 1** | Sep 9 – Nov 17, 2026 | Delivered, signed off by the stakeholder on Nov 17 | [Release 1](https://github.com/powr-soen-490/powr/releases/tag/Release1) | `Release1` (see note below) |
| Iteration 1 | Sep 9 – Oct 6 | Done | [Iteration 1 release](https://github.com/powr-soen-490/powr/releases/tag/Iteration1) · [summary below](#iteration-1-sep-9--oct-6) | [`Iteration1`](https://github.com/powr-soen-490/powr/tree/Iteration1) |
| Iteration 2 | Oct 7 – Oct 20 | Done | [Iteration 2 release](https://github.com/powr-soen-490/powr/releases/tag/Iteration2) · [summary below](#iteration-2-oct-7--oct-20) | [`Iteration2`](https://github.com/powr-soen-490/powr/tree/Iteration2) |
| Iteration 3 | Oct 21 – Nov 3 | Done | [Iteration 3 release](https://github.com/powr-soen-490/powr/releases/tag/Iteration3) · [summary below](#iteration-3-oct-21--nov-3) | [`Iteration3`](https://github.com/powr-soen-490/powr/tree/Iteration3) |
| Iteration 4 | Nov 4 – Nov 17 | Done | [Iteration 4 release](https://github.com/powr-soen-490/powr/releases/tag/Iteration4) · [summary below](#iteration-4-nov-4--nov-17) | [`Iteration4`](https://github.com/powr-soen-490/powr/tree/Iteration4) (see note below) |
| **Release 2** | Nov 18, 2026 – | In progress | — | — |
| Iteration 5 | Nov 18 – Dec 1 | In progress | [summary below](#iteration-5-nov-18--dec-1); release published on Dec 1 | `Iteration5` (on the last commit of Dec 1) |

**Note on the Release 1 tags:** `Release1` and `Iteration4` point to a Nov 10 commit; the version demoed and signed off on Nov 17 is commit [`1cd5806`](https://github.com/powr-soen-490/powr/commit/1cd5806ece76cad0ed5e467deb2b34bf1999fb91) (see the deployment record on [[Deployment Plan and Infrastructure]]).

## Release 1 at a glance

* **Period:** Sep 9 – Nov 17, 2026
* **Delivered:** U-S #1 Sign up and log in ([#38](https://github.com/powr-soen-490/powr/issues/38)), U-S #3 Connect Toast POS ([#10](https://github.com/powr-soen-490/powr/issues/10)), U-S #4 Import Toast menu and sales ([#52](https://github.com/powr-soen-490/powr/issues/52))
* **Also delivered:** research spikes, architecture and domain model, dashboard sketches, design foundations and hi-fi mockups (see [[UX and Mockups]]), CI, Codecov, staging continuous delivery, feature toggles, dependency scanning, Release Please
* **Closed:** 52 issues, 37 story points, 160 ideal hours
* **Stakeholder sign-off:** Nov 17, 2026 (see Meeting 7 in [[Meeting Minutes]] and [#22](https://github.com/powr-soen-490/powr/issues/22))

## Velocity

| | Iteration 1 | Iteration 2 | Iteration 3 | Iteration 4 | Release 1 |
|---|---|---|---|---|---|
| Dates | Sep 9 – Oct 6 | Oct 7 – Oct 20 | Oct 21 – Nov 3 | Nov 4 – Nov 17 | |
| Story points | 8 | 13 | 5 | 11 | **37** |
| Ideal hours | 19 | 48 | 36 | 57 | **160** |
| Issues closed | 7 | 8 | 12 | 25 | **52** |
| Code changes | [Iteration1](https://github.com/powr-soen-490/powr/commits/Iteration1) | [compare](https://github.com/powr-soen-490/powr/compare/Iteration1...Iteration2) | [compare](https://github.com/powr-soen-490/powr/compare/Iteration2...Iteration3) | [compare](https://github.com/powr-soen-490/powr/compare/Iteration3...1cd5806) | |

Story points come from closed stories and spikes that have an estimate in their issue. Ideal hours come from the estimates on closed tasks. Epics and issues closed as "not planned" are not counted. U-S #1 and U-S #4 have no story-point estimate, so their work only shows up in ideal hours.

Average velocity: about **9 story points** and **40 ideal hours** per iteration.

## Iteration notes

### Iteration 1 (Sep 9 – Oct 6)
* **Planned:** 8 issues. **Done:** 7.
* **Delivered:** research spikes ([#1](https://github.com/powr-soen-490/powr/issues/1)–[#5](https://github.com/powr-soen-490/powr/issues/5)), architecture and domain model diagrams ([#4](https://github.com/powr-soen-490/powr/issues/4), [#12](https://github.com/powr-soen-490/powr/issues/12)), CI pipeline ([#7](https://github.com/powr-soen-490/powr/issues/7)), Docker + database + pytest baseline, AI declaration policy ([PR #14](https://github.com/powr-soen-490/powr/pull/14)).
* **Slipped:** dashboard home page story ([#119](https://github.com/powr-soen-490/powr/issues/119)), closed in Iteration 3.
* **What went well:** we attacked the biggest risk (POS API access) first, and the stack was decided by a team poll ([#2](https://github.com/powr-soen-490/powr/issues/2)).
* **What went wrong:** tasks were only assigned on Oct 4, two days before the end of the iteration.
* **Change made:** sprint planning on the GitHub project board from Iteration 2 onward.

### Iteration 2 (Oct 7 – Oct 20)
* **Planned:** 8 issues. **Done:** 7.
* **Delivered:** backend and frontend structure ([#8](https://github.com/powr-soen-490/powr/issues/8)), personas ([#9](https://github.com/powr-soen-490/powr/issues/9)), dashboard requirements, sketches and design foundations ([#18](https://github.com/powr-soen-490/powr/issues/18)–[#20](https://github.com/powr-soen-490/powr/issues/20)), U-S #1 backend: auth tables, sign-up and login with Argon2id, restaurant scoping and owner guard ([#39](https://github.com/powr-soen-490/powr/issues/39)–[#41](https://github.com/powr-soen-490/powr/issues/41)), login and sign-up pages.
* **Slipped:** U-S #1 test suite ([#44](https://github.com/powr-soen-490/powr/issues/44)), merged Nov 3.
* **What went well:** small, fast PRs for the U-S #1 backend; design before code; first team-wide stakeholder meeting (Oct 13).
* **What went wrong:** Toast API access was still blocked on the stakeholder's side.
* **Change made:** branch-per-issue workflow (Meeting 4), and Codecov in Iteration 3 so missing tests show up on every PR.

### Iteration 3 (Oct 21 – Nov 3)
* **Planned:** 2 issues. **Done:** 2, plus 10 issues outside the milestone.
* **Delivered:** hi-fi mockups of every page ([#21](https://github.com/powr-soen-490/powr/issues/21), [#119](https://github.com/powr-soen-490/powr/issues/119)–[#124](https://github.com/powr-soen-490/powr/issues/124)), styled auth pages ([#125](https://github.com/powr-soen-490/powr/issues/125)), staging deployment on Vercel, Render and Neon ([#100](https://github.com/powr-soen-490/powr/issues/100)), `PosAdapter` interface ([#46](https://github.com/powr-soen-490/powr/issues/46)), Codecov ([#137](https://github.com/powr-soen-490/powr/issues/137)), U-S #1 test suite ([#44](https://github.com/powr-soen-490/powr/issues/44)).
* **What went well:** staging went live with automatic smoke tests; U-S #3 groundwork was done early.
* **What went wrong:** the milestone held 2 issues while we closed 12, so velocity was hard to read; long-lived PRs started piling up.
* **Change made:** at Iteration 4 planning (Meeting 6) we moved unfinished tasks into the sprint and assigned reviewers to all 6 open PRs.

### Iteration 4 (Nov 4 – Nov 17)
* **Planned:** 56 issues. **Done:** 23, plus 2 outside the milestone.
* **Delivered:** U-S #3 Toast connection (credential vault, Integrations page, `ToastAdapter`, backoff, GUID lookup, token reuse, "Needs reconnect"), U-S #4 Toast import (pipeline, import page, PII and duplicate tests), feature toggles, dependency scanning, Release Please, mock Toast data, pgAdmin, stakeholder sign-off.
* **Slipped to Release 2:** U-S #2 Invite a kitchen manager, U-S #5 Recipe builder, U-S #6 Ingredient translation, U-S #7 14-day forecast, forecasting data spike ([#51](https://github.com/powr-soen-490/powr/issues/51)).
* **What went well:** two user stories finished and signed off; CI never calls Toast; the session bug ([#149](https://github.com/powr-soen-490/powr/issues/149)) went from report to fix in two days.
* **What went wrong:** we over-committed (56 planned, 23 closed); PRs stayed open 7–12 days and were stacked; the critical path (import) finished last; the work was uneven across the team; the restaurant GUID requirement was missed until Nov 16 ([#160](https://github.com/powr-soen-490/powr/issues/160)).

## Changes for Release 2

These come from the Iteration 4 retrospective:

1. **Plan to our velocity:** at most 2 user stories per iteration, and every task we work on goes in the milestone.
2. **Small PRs with a review deadline:** one task per PR, under about 400 lines, first review within 48 hours, no stacked branches.
3. **Start with what unblocks others:** U-S #5 (recipes) first, so U-S #6 and U-S #7 can follow.
4. **Definition of done:** close a user story only when all its tasks are merged and its acceptance criteria are checked.
5. **Commit checks:** commitlint runs in CI ([#135](https://github.com/powr-soen-490/powr/issues/135)).
6. **Spread the load:** balance assignments at planning.

## Next iteration plan (Release 2)

Order follows the dependencies between stories. Owners are the current assignees on GitHub.

| Order | Story | Depends on | Owners |
|---|---|---|---|
| 1 | U-S #5 Recipe builder: tasks [#61](https://github.com/powr-soen-490/powr/issues/61), [#63](https://github.com/powr-soen-490/powr/issues/63), [#65](https://github.com/powr-soen-490/powr/issues/65) | U-S #4 (done) | gabrielshufelt, Daniel2534 |
| 1 | U-S #2 Invite a kitchen manager: [#42](https://github.com/powr-soen-490/powr/issues/42), [#115](https://github.com/powr-soen-490/powr/issues/115), [#116](https://github.com/powr-soen-490/powr/issues/116) | U-S #1 (done) | katzmaria |
| 1 | Forecasting data exploration spike [#51](https://github.com/powr-soen-490/powr/issues/51) | U-S #4 (done) | RedSquirrels, darkexcution, dmoos42 |
| 2 | U-S #6 Ingredient translation [#80](https://github.com/powr-soen-490/powr/issues/80), [#184](https://github.com/powr-soen-490/powr/issues/184) | U-S #5 | rol3293, JeremyOroc |
| 2 | U-S #7 14-day XGBoost forecast [#73](https://github.com/powr-soen-490/powr/issues/73), [#183](https://github.com/powr-soen-490/powr/issues/183) | #51 | RedSquirrels, darkexcution, gabrielshufelt, dmoos42 |
| 3 | U-S #8 Vendors, pack sizes and order rules [#67](https://github.com/powr-soen-490/powr/issues/67) | — | Riasy7, yassinehajou, katzmaria |
| 3 | U-S #10 Recommended order per vendor [#92](https://github.com/powr-soen-490/powr/issues/92) | U-S #6, U-S #7, U-S #8 | — |
| 3 | U-S #16 Dashboard v2 [#191](https://github.com/powr-soen-490/powr/issues/191) | design spike [#190](https://github.com/powr-soen-490/powr/issues/190) | fuji2828, RedSquirrels, Daniel2534 |

Also planned: the security fix that scopes POS credentials to each restaurant (see [[Security]]).

---

# Release 2 (in progress)

## Iteration 5 (Nov 18 – Dec 1)

### Planned
Opened at the start of the iteration (Nov 18), following the Release 1 retrospective ("start with what unblocks others", "at most 2 user stories per iteration"):
* **Dashboard v2 design:** design meeting spike [#190](https://github.com/powr-soen-490/powr/issues/190) (fuji2828, RedSquirrels, katzmaria, Daniel2534), U-S #16 Dashboard v2 [#191](https://github.com/powr-soen-490/powr/issues/191), UI/UX changes [#192](https://github.com/powr-soen-490/powr/issues/192)
* **Recipes:** U-S #5 recipe builder backend ([draft PR #181](https://github.com/powr-soen-490/powr/pull/181), gabrielshufelt)
* **Forecasting:** 14-day XGBoost forecast [#183](https://github.com/powr-soen-490/powr/issues/183) (RedSquirrels, darkexcution, gabrielshufelt, dmoos42), data exploration spike [#51](https://github.com/powr-soen-490/powr/issues/51)
* **Vendors:** marketplace data spike [#185](https://github.com/powr-soen-490/powr/issues/185) (Riasy7, yassinehajou, katzmaria), U-S #9 vendor marketplace [#186](https://github.com/powr-soen-490/powr/issues/186) (rol3293, JeremyOroc)
* **Accounts:** U-S #2 invite flow ([draft PR #166](https://github.com/powr-soen-490/powr/pull/166), katzmaria)
* **Release 1 feedback:** repository cleanup chore [#194](https://github.com/powr-soen-490/powr/issues/194) and the code-quality fixes

### Delivered (merged)
| PR | What | Author |
|---|---|---|
| [#195](https://github.com/powr-soen-490/powr/pull/195) | Hi-fi mockups of every screen (Canva) and the brand identity / Dashboard v2 UI proposal, in `docs/design/` (input for [#190](https://github.com/powr-soen-490/powr/issues/190)) | katzmaria |
| [#196](https://github.com/powr-soen-490/powr/pull/196) | `AI_USAGE.md`: AI tools, AI-assisted features, how AI code was checked, problems found (Release 1 feedback, category 8) | katzmaria |
| [#197](https://github.com/powr-soen-490/powr/pull/197) | Code-quality refactor: dead code removed, one shared Toast adapter lookup, credential save/update merged (Release 1 feedback, category 3) | katzmaria |
| [#198](https://github.com/powr-soen-490/powr/pull/198) | Repository layout (part 1 of [#194](https://github.com/powr-soen-490/powr/issues/194)): root 18 → 10 files, configs into `.github/`, `e2e/` and `infra/`, docs by topic, tests next to their code, new Forecast and Settings tests, `docs/retrospectives/` for the Release 3 LLL | katzmaria |

### In review / in progress
| PR | What | Author | Status |
|---|---|---|---|
| [#181](https://github.com/powr-soen-490/powr/pull/181) | Recipe builder backend (U-S #5) | gabrielshufelt | Draft |
| [#166](https://github.com/powr-soen-490/powr/pull/166) | Invite flow for kitchen managers (U-S #2): merge conflicts fixed, 511 tests pass | katzmaria | Ready to mark for review |

### Meetings
See [[Meeting Minutes]]: frontend design meeting on the Dashboard v2 designs ([#190](https://github.com/powr-soen-490/powr/issues/190)).

### To complete on Dec 1 (when the iteration closes)
* **Velocity:** story points and ideal hours of the issues closed in the iteration, and the contractor estimate (ideal hours × $50 + 15%).
* **Did we do what we planned?** What slipped to Iteration 6 and why.
* **Retrospective:** what went well, what went wrong, what we will improve.
* **Breakdown by individual:** each member's own description, with links.
* **Official notes:** the "Iteration 5" GitHub Release (pre-release) with the tag `Iteration5` on the last commit of the iteration; link it in the table at the top.

