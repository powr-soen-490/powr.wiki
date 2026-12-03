This page summarizes every release and iteration: what we planned, what we delivered, our velocity, and what we changed afterwards. The official notes for each release and iteration are the **GitHub Releases** (as the course structure asks); this page summarizes them and links to each one.

## Releases and iterations

| | Dates | Status | Official notes | Tag |
|---|---|---|---|---|
| **Release 1** | Sep 9 – Nov 17, 2026 | Delivered, signed off by the stakeholder on Nov 17 | [Release 1](https://github.com/powr-soen-490/powr/releases/tag/Release1) | [`Release1`](https://github.com/powr-soen-490/powr/tree/Release1) |
| Iteration 1 | Sep 9 – Oct 6 | Done | [Iteration 1 release](https://github.com/powr-soen-490/powr/releases/tag/Iteration1) · [summary below](#iteration-1-sep-9--oct-6) | [`Iteration1`](https://github.com/powr-soen-490/powr/tree/Iteration1) |
| Iteration 2 | Oct 7 – Oct 20 | Done | [Iteration 2 release](https://github.com/powr-soen-490/powr/releases/tag/Iteration2) · [summary below](#iteration-2-oct-7--oct-20) | [`Iteration2`](https://github.com/powr-soen-490/powr/tree/Iteration2) |
| Iteration 3 | Oct 21 – Nov 3 | Done | [Iteration 3 release](https://github.com/powr-soen-490/powr/releases/tag/Iteration3) · [summary below](#iteration-3-oct-21--nov-3) | [`Iteration3`](https://github.com/powr-soen-490/powr/tree/Iteration3) |
| Iteration 4 | Nov 4 – Nov 17 | Done | [Iteration 4 release](https://github.com/powr-soen-490/powr/releases/tag/Iteration4) · [summary below](#iteration-4-nov-4--nov-17) | [`Iteration4`](https://github.com/powr-soen-490/powr/tree/Iteration4) |
| **Release 2** | Nov 18, 2026 – Feb 5, 2027 | In progress | — | — |
| Iteration 5 | Nov 18 – Dec 1 | Done | [Iteration 5 release](https://github.com/powr-soen-490/powr/releases/tag/Iteration5) · [summary below](#iteration-5-nov-18--dec-1) | [`Iteration5`](https://github.com/powr-soen-490/powr/tree/Iteration5) |
| Iteration 6 | Dec 2 – Dec 15 | In progress | [plan below](#next-iteration-plan-iteration-6-dec-2--dec-15) | `Iteration6` (on the last commit of Dec 15) |
| Iteration 7 | Dec 16 – Jan 19 | Planned | — | — |
| Iteration 8 | Jan 20 – Feb 5 | Planned (Release 2 ships Feb 5) | — | — |

**Note on the Release 1 tags:** `Release1` and `Iteration4` first pointed to a Nov 10 commit. On Nov 30 we moved them to [`1cd5806`](https://github.com/powr-soen-490/powr/commit/1cd5806ece76cad0ed5e467deb2b34bf1999fb91), the version demoed and signed off on Nov 17 (see the deployment record on [[Deployment Plan and Infrastructure]]).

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
| Code changes | [Iteration1](https://github.com/powr-soen-490/powr/commits/Iteration1) | [compare](https://github.com/powr-soen-490/powr/compare/Iteration1...Iteration2) | [compare](https://github.com/powr-soen-490/powr/compare/Iteration2...Iteration3) | [compare](https://github.com/powr-soen-490/powr/compare/Iteration3...Iteration4) | |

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

# Release 2 (in progress)

## Iteration 5 (Nov 18 – Dec 1)

Official notes: [Iteration 5 release](https://github.com/powr-soen-490/powr/releases/tag/Iteration5) · code: [Iteration4...Iteration5](https://github.com/powr-soen-490/powr/compare/Iteration4...Iteration5) (119 commits, last commit [`8bd5149`](https://github.com/powr-soen-490/powr/commit/8bd5149) on Dec 1)

* **Planned (milestone):** the Dashboard v2 design spike ([#190](https://github.com/powr-soen-490/powr/issues/190)) and the repository clean-up ([#194](https://github.com/powr-soen-490/powr/issues/194)). Both done.
* **Also delivered, ahead of plan:**
  * U-S #5 recipe builder ([PR #181](https://github.com/powr-soen-490/powr/pull/181); planned for Iteration 6)
  * U-S #8 vendors, pack sizes and order rules ([PR #203](https://github.com/powr-soen-490/powr/pull/203); planned for Iteration 7)
  * the Dashboard v2 redesign ([#192](https://github.com/powr-soen-490/powr/issues/192), [PR #206](https://github.com/powr-soen-490/powr/pull/206); see [[UX and Mockups]])
  * the forecasting baselines spike ([#51](https://github.com/powr-soen-490/powr/issues/51), [PR #200](https://github.com/powr-soen-490/powr/pull/200)) and the vendor data spike ([#185](https://github.com/powr-soen-490/powr/issues/185))
  * the Release 1 feedback fixes: `AI_USAGE.md` ([PR #196](https://github.com/powr-soen-490/powr/pull/196), [#199](https://github.com/powr-soen-490/powr/pull/199)), the code-quality refactor ([PR #197](https://github.com/powr-soen-490/powr/pull/197)) and the clean-up ([PR #198](https://github.com/powr-soen-490/powr/pull/198), [#201](https://github.com/powr-soen-490/powr/pull/201))
* **Dropped:** U-S #2 (invite a kitchen manager, [#114](https://github.com/powr-soen-490/powr/issues/114)). On Nov 30 the stakeholder told us he is the only user, so the story and its tasks were closed as not planned; its backend ([PR #166](https://github.com/powr-soen-490/powr/pull/166)) was already merged.
* **In review at the end:** U-S #9 vendor marketplace ([PR #207](https://github.com/powr-soen-490/powr/pull/207)).
* **Velocity:** 2 user stories (U-S #5, U-S #8); at least 75 ideal hours of estimated tasks; at least $4,312.50 at our contractor rate (see [[Budget]]).
* **Retrospective in short:** we did a lot early, which protects the holiday iteration, but four feature PRs were merged on the last day; we will confirm each story with the stakeholder before building it, and merge small PRs during the iteration.

## Next iteration plan: Iteration 6 (Dec 2 – Dec 15)

Planned at the sprint planning meeting on Dec 1 and updated on Dec 2 with the [Onboarding v1](https://github.com/powr-soen-490/powr/issues/108) and [Landing page v1](https://github.com/powr-soen-490/powr/issues/31) epics. Items are ordered by priority, then by what blocks what; the Gantt chart below shows the target dates and the critical path. Story points, priority and owners come from the [project board](https://github.com/orgs/powr-soen-490/projects/2/views/2); sub-issues are in brackets.

### Prioritized plan

| # | Priority | Work | Issues | Points | Owners | Blocked by |
|---|---|---|---|---|---|---|
| 1 | P0 | U-S #7 14-day dish forecast with XGBoost (in progress) | [#73](https://github.com/powr-soen-490/powr/issues/73) ([#183](https://github.com/powr-soen-490/powr/issues/183), [#202](https://github.com/powr-soen-490/powr/issues/202)) | 8 | RedSquirrels, gabrielshufelt, dmoos42, darkexcution | — |
| 2 | P0 | Release 1 feedback fixes: POS code quality, security and CI, model selection, frontend, traceability | [#210](https://github.com/powr-soen-490/powr/issues/210), [#211](https://github.com/powr-soen-490/powr/issues/211), [#212](https://github.com/powr-soen-490/powr/issues/212), [#213](https://github.com/powr-soen-490/powr/issues/213), [#214](https://github.com/powr-soen-490/powr/issues/214) | 8 | See each issue | — |
| 3 | P2* | Onboarding models: users, restaurants and POS connections | [#205](https://github.com/powr-soen-490/powr/issues/205) | 3 | yassinehajou, Riasy7 | — |
| 4 | P0 | Transactional email service | [#215](https://github.com/powr-soen-490/powr/issues/215) | 2 | dmoos42, darkexcution | [#205](https://github.com/powr-soen-490/powr/issues/205) |
| 5 | P0 | U-S #24 Onboarding v1 hi-fi mockups | [#218](https://github.com/powr-soen-490/powr/issues/218) ([#223](https://github.com/powr-soen-490/powr/issues/223)) | 3 | gabrielshufelt | [#205](https://github.com/powr-soen-490/powr/issues/205) |
| 6 | P0 | U-S #17 Control who gets into powr | [#217](https://github.com/powr-soen-490/powr/issues/217) ([#220](https://github.com/powr-soen-490/powr/issues/220)) | 5 | RedSquirrels, katzmaria | [#205](https://github.com/powr-soen-490/powr/issues/205), [#215](https://github.com/powr-soen-490/powr/issues/215) |
| 7 | P0 | U-S #28 Set up my restaurant in powr | [#219](https://github.com/powr-soen-490/powr/issues/219) ([#226](https://github.com/powr-soen-490/powr/issues/226), [#227](https://github.com/powr-soen-490/powr/issues/227), [#228](https://github.com/powr-soen-490/powr/issues/228)) | 8 | yassinehajou, Riasy7 | [#205](https://github.com/powr-soen-490/powr/issues/205), [#217](https://github.com/powr-soen-490/powr/issues/217), [#218](https://github.com/powr-soen-490/powr/issues/218) |
| 8 | P0 | U-S #6 Translate dish sales and forecasts into ingredients | [#80](https://github.com/powr-soen-490/powr/issues/80) ([#184](https://github.com/powr-soen-490/powr/issues/184)) | 5 | rol3293, JeremyOroc | Forecasts from [#73](https://github.com/powr-soen-490/powr/issues/73) |
| 9 | P0 | Move the dashboard to `/app` | [#229](https://github.com/powr-soen-490/powr/issues/229) | 2 | yassinehajou, rol3293 | — |
| 10 | P1 | U-S #20 Request access from the landing page | [#231](https://github.com/powr-soen-490/powr/issues/231) ([#234](https://github.com/powr-soen-490/powr/issues/234)) | 2 | dmoos42, darkexcution | [#215](https://github.com/powr-soen-490/powr/issues/215), [#220](https://github.com/powr-soen-490/powr/issues/220) |
| 11 | P1 | Forgot password: emailed reset link | [#216](https://github.com/powr-soen-490/powr/issues/216) | 1 | rol3293, JeremyOroc | [#205](https://github.com/powr-soen-490/powr/issues/205), [#215](https://github.com/powr-soen-490/powr/issues/215) |
| 12 | P2 | U-S #19 Discover powr on the landing page | [#230](https://github.com/powr-soen-490/powr/issues/230) ([#232](https://github.com/powr-soen-490/powr/issues/232), [#233](https://github.com/powr-soen-490/powr/issues/233)) | 8 | RedSquirrels, gabrielshufelt, fuji2828 | [#229](https://github.com/powr-soen-490/powr/issues/229) |
| 13 | P2 | Schema to Alembic migrations, models in `app/models/` | [#204](https://github.com/powr-soen-490/powr/issues/204) | 3 | gabrielshufelt | — |
| 14 | — | LLL spikes | [#172](https://github.com/powr-soen-490/powr/issues/172), [#174](https://github.com/powr-soen-490/powr/issues/174) | — | Riasy7, yassinehajou | — |

**Total: 58 story points** (8 in progress, 50 not started). The LLL spikes are not pointed.

\* [#205](https://github.com/powr-soen-490/powr/issues/205) is P2 on the board, but every Onboarding v1 item depends on it, so it is scheduled early.

### Gantt chart and critical path

Target dates, worked out from the blocked-by links on each issue. Red bars are the critical path: [#205](https://github.com/powr-soen-490/powr/issues/205) → [#215](https://github.com/powr-soen-490/powr/issues/215) → [#220](https://github.com/powr-soen-490/powr/issues/220) → [#226](https://github.com/powr-soen-490/powr/issues/226) → [#219](https://github.com/powr-soen-490/powr/issues/219), joined by John's sign-off on the onboarding mockups on Dec 9. There is almost no slack on it, so [#205](https://github.com/powr-soen-490/powr/issues/205) should move to P0.

```mermaid
gantt
    title Iteration 6 (Dec 2 – Dec 15): target dates
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    todayMarker off

    section Onboarding v1
    205 Onboarding models                 :crit, m205, 2026-12-02, 3d
    215 Email service                     :crit, e215, after m205, 2d
    223 Onboarding mockups                :o223, after m205, 4d
    John signs off onboarding mockups     :milestone, crit, s223, 2026-12-09, 0d
    220 Access requests and invite links  :crit, a220, after e215, 4d
    227 and 228 backend parts             :b227, after m205, 5d
    226 Account and restaurant from invite :crit, s226, after a220 s223, 3d
    219 Wrap-up demo and sign-off        :crit, w219, after s226, 2d
    216 Forgot password                   :f216, after e215, 2d

    section Landing page v1
    229 Move the dashboard to /app        :d229, 2026-12-02, 2d
    232 Landing page mockup               :l232, after d229, 5d
    John signs off landing mockup         :milestone, s232, 2026-12-09, 0d
    234 Request access form               :r234, after a220, 3d
    233 Build the landing page            :l233, after s232, 5d

    section Forecasting
    183 Forecast model and backtest       :f183, 2026-12-02, 3d
    202 Forecast job and page             :f202, after f183, 5d
    184 Ingredient usage                  :i184, after f183, 6d

    section Other
    210 to 214 Release 1 feedback fixes   :r1, 2026-12-02, 4d
    204 Alembic migrations                :a204, 2026-12-10, 4d
    172 and 174 LLL spikes                :lll, 2026-12-02, 14d
    Review and Iteration6 tag             :milestone, crit, done6, 2026-12-15, 0d
```

**Changed since the Dec 1 plan:** U-S #9 vendor marketplace is done ([#186](https://github.com/powr-soen-490/powr/issues/186), [PR #207](https://github.com/powr-soen-490/powr/pull/207)); U-S #6 moved up from Iteration 7; loading states ([#193](https://github.com/powr-soen-490/powr/issues/193)) and the new Home page are not on the Iteration 6 board.

**Then:** Iteration 7 (Dec 16 – Jan 19) is not planned on the board yet; Iteration 8 (Jan 20 – Feb 5) keeps recommended orders per vendor (U-S #10, [#189](https://github.com/powr-soen-490/powr/issues/189)) and the Release 2 package.
