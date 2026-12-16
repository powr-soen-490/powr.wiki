# Capstone Team: Meeting Minutes

Meetings are grouped by iteration (dates from [[Iterations and Releases]]). Each meeting lists the date, who attended, the notes and the action items.

| Iteration | Meeting | Date | Type |
|---|---|---|---|
| 1 (Sep 9 – Oct 6) | 1. Initial brainstorming and topic selection | Sep 9 | Team |
| | 2. First task assignments | Oct 4 | Team |
| 2 (Oct 7 – Oct 20) | 3. First team-wide meeting with the stakeholder | Oct 13 | Stakeholder |
| | 4. Stakeholder debrief and sprint planning | Oct 13 | Team |
| 3 (Oct 21 – Nov 3) | 5. Progress check and Release 1 planning | Oct 27 | Team |
| 4 (Nov 4 – Nov 17) | 6. Sprint planning for Iteration 4 | Nov 4 | Team |
| | 7. Release 1 stakeholder sign-off | Nov 17 | Stakeholder |
| 5 (Nov 18 – Dec 1) | 8. Dashboard improvements based on stakeholder feedback | Nov 19 | Frontend team |
| | 9. First machine learning meeting | Nov 24 | ML team |
| | 10. Release 1 review | Dec 1 | Team |

***

## Iteration 1 (Sep 9 – Oct 6, 2026)

### Meeting 1: Initial Brainstorming & Topic Selection

* **Date:** September 9, 2026, 8:00 PM – 9:00 PM
* **Attendance:** All 11 members
* **Note taker:** Gabriel

**Notes**

* Held the first team coordination call on Discord to brainstorm potential capstone topics.
* Discussed early concepts, including city road maintenance/pothole tracking and B2B SaaS tooling.
* Agreed that each member would draft at least one project idea in a shared document by the following evening.

**Action items**

* Submit project proposals to the shared Google Doc by **Sept 10 at 9:00 PM** *(All members)*
* Contact Dr. Morales about the technical and regulatory viability of the city road tracking idea *(Gabriel)*
* Set up a Google Form poll for the team to vote on the final proposal *(Gabriel)*

### Meeting 2: First Task Assignments

* **Date:** October 4, 2026, 9:00 PM – 10:00 PM
* **Attendance:** 8 members (Backend, POS and Documentation teams, with Gabriel and Sitherankan)
* **Note taker:** Daniel

**Notes**

* **Sub-teams:**
  * **Backend:** app architecture and foundations
  * **POS & Integrations:** POS provider outreach, sandbox research, Toast POS access
  * **Documentation:** architecture diagram, system sequence diagram, domain diagram
* **Tech stack** (finalized after a Discord poll and team consensus): React (TypeScript) for the frontend, Python (FastAPI) for the backend, PostgreSQL for the database.
* **Repository:** discussed the project structure for the repository.

**Action items**

* Create a sub-issue under #4 for the domain model, system sequence and architecture diagrams, then close #4 *(Daniel, Maria)*
* Start repository scaffolding (#8) and create infrastructure issues for the app foundations *(Ahmad, Maria, Yassine)*
* Reach out to POS providers and coordinate Toast POS access with the stakeholder *(Jeremy, Hawad)*

***

## Iteration 2 (Oct 7 – Oct 20, 2026)

### Meeting 3: First Team-wide Meeting with the Stakeholder

* **Date:** October 13, 2026, 10:00 AM – 11:00 AM
* **Attendance:** 8 members + John (stakeholder)
* **Note takers:** Gabriel and Daniel
* **Recording:** [Google Drive folder](https://drive.google.com/drive/folders/1vcQ4qMf9BbruiVLEnUsP48cDUZVStAcg)
* **Minutes:** [Google Doc](https://docs.google.com/document/d/1jHpwd5JIylhd2wtB4_hDHoDZlwheL1p5MyAxGYkL1rA/edit?tab=t.36s4alemppm6) (summary in the debrief, Meeting 4)

### Meeting 4: Stakeholder Debrief & Sprint Planning

* **Date:** October 13, 2026, 8:00 PM – 9:30 PM
* **Attendance:** 10 members
* **Note taker:** Maria
* **Original minutes:** [Google Doc](https://docs.google.com/document/d/1OHRTQ9eJ7IfKHYHDL9dJOWRNFDcpmcANbR98ymmTxdk/edit?tab=t.36s4alemppm6)

**Notes**

* **Debrief of the morning meeting with John** *(recording uploaded for the team)*
  * Introduced the team, presented our product vision and walked him through a rough roadmap.
  * Confirmed how to reach him. He is still waiting on his Toast POS credentials.
  * He is busy this week but available starting Monday, October 19.
  * **Key pain point:** ordering is driven by uncertainty (weather, trends, unexpected catering events), so he prefers to under-order rather than over-order.
  * **Feature requests:** a marketplace-style page to browse ingredients from local vendors and compare prices, plus notifications when a deal is available.
  * Agreed on biweekly stakeholder meetings on **Tuesdays at 6:00 PM** (subject to change).
* **Code conventions and workflow**
  * Open branches directly from the GitHub issue being worked on.
  * One branch per user story, which acts as that story's development branch.
  * Each task or sub-issue is either its own commit or its own feature branch off the user story branch.
* **Sprint planning:** went through the GitHub project board to plan the next sprint.
* **Rough sketches:** reviewed the rough UI sketches together and shared feedback.

**Action items**

* Message John to ask how he wants to manage permissions
* Add a UI task to issue #10

***

## Iteration 3 (Oct 21 – Nov 3, 2026)

### Meeting 5: Progress Check & Release 1 Planning

* **Date:** October 27, 2026, 8:00 PM – 9:00 PM
* **Attendance:** 9 members
* **Note taker:** Daniel

**Notes**

* **Progress tracking:** went around the team to check progress on current issues.
* **Conventional Commits:** discussed whether the team needs to follow Conventional Commits for commit messages.
* **Mandatory CEAB LLL tracking:** went over the course requirement for Life-Long Learning (LLL) tracking.
  * Each LLL item needs its own issue linked to the **Release 1** milestone.
  * **Issue title format:** `[LLL] [Architecture: <Subsystem/Module Name>] Spike – <Technical Unknown>`
  * **Issue body must include:**
    1. **Architectural Context:** the component, layer or non-functional requirement from the System Architecture Document that the spike addresses
    2. **Knowledge Gap:** why the team's current academic background doesn't cover this task
    3. **Targeted Learning Plan:** the professional or primary sources to study (official docs, specifications, RFCs)
    4. **Definition of Done:** a measurable proof-of-concept success criterion (e.g. a local compiled sandbox or a benchmark threshold)
  * Open question: whether the LLL tag applies to all issues or only current ones (to confirm with the professor).
* **Mockup feedback:** reviewed the hi-fi mockups (#21) and shared feedback.

**Action items**

* Finish deployment and continuous delivery, and add a dependency scanner *(Sitherankan, Dylan)*, by **Release 1**
* Set up the Release Please CHANGELOG *(Ahmad)*, by **Release 1**
* Work on documentation *(Daniel)*, by **Release 1**
* Update the PR and issue templates for the LLL tag *(Gabriel)*
* Email the professor to clarify deadlines, ask whether LLL applies to all issues or only current ones, ask about the demo, and confirm the LLL spike issue requirements *(Gabriel)*, by **October 28**

***

## Iteration 4 (Nov 4 – Nov 17, 2026)

### Meeting 6: Sprint Planning for Iteration 4

* **Date:** November 4, 2026, 8:00 PM – 9:00 PM
* **Attendance:** 9 members
* **Note taker:** Gabriel
* **Notes document:** [Google Doc](https://docs.google.com/document/d/1DCFS9qJzZACctA2eSBAi6glbTnhY8sOhcgywhBcmYNA/edit?tab=t.36s4alemppm6)

**Agenda**

| Topic | Time |
|---|---|
| Revisit last week's action items | 5 min |
| GitHub project board updates | 5 min |
| Stakeholder sign-offs | 5 min |
| GitHub release branches and versioning | 5 min |
| Pull requests | 5 min |
| Sprint planning | 30 min |
| Action items | 5 min |

**Notes**

* Moved unfinished tasks from Iteration 3 into the Iteration 4 plan.
* Added user stories #3 (Toast sales history) and #4 (recipe mapping) to the Iteration 4 plan.
* Assigned tasks to team members based on sprint capacity.
* Assigned reviewers to all 6 open PRs, with the goal of closing all of them by the end of the week.

### Meeting 7: Release 1 Stakeholder Sign-off

* **Date:** November 17, 2026, 6:00 PM – 7:00 PM
* **Attendance:** 10 members + John (stakeholder)
* **Note taker:** Daniel

**Notes**

* **Sign-off process:** demoed the first 5 user stories to John and asked for his approval on each one. John confirmed his approval by email using our sign-off form (CC'd to the professor).

| User story | Result | John's comments |
|---|---|---|
| U-S #1: Sign up and log in ([#38](https://github.com/powr-soen-490/powr/issues/38)) | Approved | None |
| U-S #2: Invite a kitchen manager with limited permissions ([#114](https://github.com/powr-soen-490/powr/issues/114)) | Approved | We also walked him through each dashboard page (below) |
| U-S #3: Connect the restaurant's Toast POS ([#10](https://github.com/powr-soen-490/powr/issues/10)) | Approved | None |
| U-S #4: Import Toast menu and sales history ([#52](https://github.com/powr-soen-490/powr/issues/52)) | Approved | None |
| U-S #5: Recipe builder ([#60](https://github.com/powr-soen-490/powr/issues/60)) | Approved | None |

**Dashboard pages (all approved):**

* **Dashboard:** all good. He liked the week/month/year filter on cost avoided.
* **Recommended orders:** he'd like to see previous weeks' orders to compare price changes, for example the line total showing +/- a percentage from the previous order, or a new column for it. He'd also like a notification when an ingredient goes down in price.
* **Forecast:** likes our idea.
* **Menu mapping:** the same ingredients are used across different plates, so he'd like to create sub-recipes or sides that act as ingredients (homemade foods like feta and tzatziki). Items like soda don't need to be mapped.
* **Inventory & vendors:** nice, clean layout.
* **Settings:** approved.

**Action items**

* Add the `stakeholder sign-off` label and a sign-off comment to issues #38, #114, #10, #52 and #60 *(Daniel)*, by **November 17**
* Close the review and sign-off issue ([#22](https://github.com/powr-soen-490/powr/issues/22)) *(Daniel)*, by **November 17**
* Write the Release 1 notes *(Maria)*, by **November 17**

***

## Iteration 5 (Nov 18 – Dec 1, 2026)

### Meeting 8: Dashboard Improvements Based on Stakeholder Feedback

* **Date:** November 19, 2026, 8:00 PM – 9:00 PM
* **Attendance:** Daniel, Jeremy, Paul, Maria
* **Note taker:** Daniel

**Notes**

* Talked about improving the app's dashboard (for example, adding images and using a color palette similar to the restaurant's).
* Suggested some design ideas for the logo.

**Action items**

* Design a logo and update the dashboard
* Email the stakeholder to get feedback on the dashboard improvements
* Get feedback and suggestions from the other team members on the logo and dashboard

### Meeting 9: First Machine Learning Meeting

* **Date:** November 24, 2026, 7:45 PM – 9:00 PM
* **Attendance:** Dylan, Sith, Paul, Gabriel
* **Note taker:** Paul

**Notes**

* Went over the XGBoost documentation.
* Number of models: decided on one big model for most dishes, with separately fine-tuned models for specific dishes such as the top 10.
* Watched a video on using XGBoost ([YouTube](https://www.youtube.com/watch?v=vV12dGe_Fho&t=695s)).

**Action items**

* Research XGBoost
* Collect Toast sales data to train the model
* Start a first model (it doesn't need to be accurate yet, just to check that it works)

### Meeting 10: Release 1 Retrospective

* **Date:** December 1, 2026, 8:00 PM – 9:45 PM
* **Attendance:** All 11 members (Hawad, Daniel, Maria, Jeremy F., Yassine, Dylan, Jeremy O., Paul, Ahmad, Gabriel, Sitherankan)
* **Note taker:** Paul
* **Note document:** [Google doc](https://docs.google.com/document/d/1OYhUF2J9z5LuEPiBrv7DhF8t7VJ6C_LgfkRY2qasxvQ/edit?tab=t.36s4alemppm6)

**Notes**
* GitHub conventions (project board, record demo, estimations, priority, contributions)
* Review grade (improvements for next release)
* Dashboard V2 mockup feedback

**Action items**
* Contributions per iteration
* Grade feedback
* Onboarding V1
* Landing page V1
* Epic #6 (Demand forecasting)
* Dashboard V2 finalization (animations)
* Release 1 Corrections

