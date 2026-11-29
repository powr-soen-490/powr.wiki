# Capstone Team: Meeting Minutes

## Meeting 1: Initial Brainstorming & Topic Selection

* **Date:** September 9, 2026
* **Time:** 8:00 PM – 9:00 PM
* **Attendance:** All 11 members
* **Note taker:** Gabriel

### Notes

* Held the first team coordination call on Discord to brainstorm potential capstone topics.
* Discussed early concepts, including city road maintenance/pothole tracking and B2B SaaS tooling.
* Agreed that each member would draft at least one project idea in a shared document by the following evening.

### Action Items

* Submit project proposals to the shared Google Doc by **Sept 10 at 9:00 PM** *(All members)*
* Contact Dr. Morales about the technical and regulatory viability of the city road tracking idea *(Gabriel)*
* Set up a Google Form poll for the team to vote on the final proposal *(Gabriel)*

## Meeting 2: First Task Assignments

* **Date:** October 4, 2026
* **Time:** 9:00 PM – 10:00 PM
* **Attendance:** 8 members (Backend, POS, and Documentation teams, with Gabriel and Sitherankan)
* **Note taker:** Daniel

### Notes

**Sub-team assignments**

* **Backend:** App architecture and foundations
* **POS & Integrations:** POS provider outreach, sandbox research, Toast POS access
* **Documentation:** Architecture diagram, system sequence diagram, domain diagram

**Tech stack** (finalized after a Discord poll and team consensus)

* **Frontend:** React (TypeScript)
* **Backend:** Python (FastAPI)
* **Database:** PostgreSQL

**Repository**

* Discussed the project structure setup for the repository.

### Action Items

* Create a sub-issue under #4 for the domain model, system sequence, and architecture diagrams, then close #4 *(Daniel, Maria)*
* Start repository scaffolding (#8) and create infrastructure issues for the app foundations *(Ahmad, Maria, Yassine)*
* Reach out to POS providers and coordinate Toast POS access with the stakeholder *(Jeremy, Hawad)*

## Meeting 3: First team-wide meeting with stakeholder
* **Date:** October 13, 2026
* **Time:** 10:00 AM – 11:00 AM
* **Attendance:** 8 members 
* **Note taker:** Gabriel & Daniel
* **Link to the recording**: https://drive.google.com/drive/folders/1vcQ4qMf9BbruiVLEnUsP48cDUZVStAcg
* **Meeting minutes document**: https://docs.google.com/document/d/1jHpwd5JIylhd2wtB4_hDHoDZlwheL1p5MyAxGYkL1rA/edit?tab=t.36s4alemppm6

## Meeting 4: Stakeholder Debrief & Sprint Planning

* **Date:** October 13, 2026
* **Time:** 8:00 PM – 9:30 PM
* **Attendance:** 10 members 
* **Note taker:** Maria
* **Meeting minutes (original document)**: https://docs.google.com/document/d/1OHRTQ9eJ7IfKHYHDL9dJOWRNFDcpmcANbR98ymmTxdk/edit?tab=t.36s4alemppm6
### Notes
**Debrief: morning meeting with John** *(recording uploaded for the team)*

* Introduced the team, presented our product vision, and walked him through a rough roadmap.
* Confirmed how to reach him. He is still waiting on his Toast POS credentials.
* He is busy this week but will be available starting Monday, October 19.
* **Key pain point:** Ordering is driven by uncertainty (weather, trends, unexpected catering events, etc.), so he prefers to under-order rather than over-order.
* **Feature requests:** A marketplace-style page to browse ingredients from local vendors and compare prices, plus notifications when a deal is available.
* Agreed to biweekly stakeholder meetings on **Tuesdays at 6:00 PM** (subject to change).

**Code conventions & workflow**

* Open branches directly from the GitHub issue being worked on.
* One branch per user story, which acts as that story's development branch.
* Each task or sub-issue is either its own commit or its own feature branch off the user story branch.

**Sprint planning**

* Went through the GitHub project board to plan the upcoming sprint.

**Rough sketches**

* Reviewed the rough UI sketches together and shared feedback.

### Action Items

* Message John to ask how he wants to manage permissions
* Add a UI task to issue #10

## Meeting 5: Progress Check & Release 1 Planning

* **Date:** October 27, 2026
* **Time:** 8:00 PM – 9:00
* **Attendance:** 9 members
* **Note taker:** Daniel

### Notes

**Progress tracking**

* Went around the team to check progress on current issues.

**Conventional Commits**

* Discussed whether the team needs to follow Conventional Commits for commit messages.

**Mandatory CEAB LLL tracking**

* Went over the course requirement for Lifelong Learning (LLL) tracking.
* Each LLL item needs a dedicated issue linked to the **Release 1** milestone.
* **Issue title format:** `[LLL] [Architecture: <Subsystem/Module Name>] Spike – <Technical Unknown>`
* **Issue body must include:**
  1. **Architectural Context:** the component, layer or non-functional requirement from the System Architecture Document that the spike addresses
  2. **Knowledge Gap:** why the team's current academic background doesn't cover this task
  3. **Targeted Learning Plan:** the professional or primary sources to study (official docs, specifications, RFCs)
  4. **Definition of Done:** a measurable proof-of-concept success criterion (e.g. a local compiled sandbox or a benchmark threshold)
* Open questions: whether the LLL tag applies to all issues or only current ones (to confirm with the professor).

**Mockup feedback**

* Reviewed the hi-fi mockups (#21) and shared feedback.

### Action Items

* Finish deployment and continuous delivery, and add a dependency scanner *(Sitherankan, Dylan)*, by **Release 1**
* Set up the Release Please CHANGELOG *(Ahmad)*, by **Release 1**
* Work on documentation *(Daniel)*, by **Release 1**
* Update the PR and issue templates for the LLL tag *(Gabriel)*
* Email the professor to clarify deadlines, ask whether LLL applies to all issues or only current ones, ask about the demo, and confirm the LLL spike issue requirements *(Gabriel)*, by **October 28**


## Meeting 6: Sprint planning for iteration 4
* **Date:** November 4, 2026
* **Time:** 8:00 PM – 9:00 PM
* **Attendance:** 9 members
* **Note taker:** Gabriel
* [Link to meeting notes](https://docs.google.com/document/d/1DCFS9qJzZACctA2eSBAi6glbTnhY8sOhcgywhBcmYNA/edit?tab=t.36s4alemppm6)

### Agenda
Topic | Time
-- | --
Revisit last week’s action items | 5 min
GitHub project board updates | 5 min
Stakeholder signoffs | 5 min
GitHub release branches & versioning | 5 min
Pull requests | 5 min
Sprint planning | 30 minutes
Action items | 5 min

### Notes
* Moved unfinished tasks from iteration 3 into sprint plan for iteration 4
* Added user stories #3 (toast sales history) and #4 (recipe mapping) to iteration 4 plan
* Assigned tasks to team members based on sprint capacity
* Assigned reviewers to all 6 open PRs of closing all of the open ones by the end of the week

## Meeting 7: Release 1 Stakeholder Sign-off
* **Date:** November 17, 2026
* **Time:** 6:00 – 7:00
* **Attendance:** 10 members + John (stakeholder)
* **Note taker:** Daniel

### Notes

**Sign-off process**

* Demoed the first 5 user stories to John and asked for his approval on each one.
* John confirmed his approval by email using our sign-off form (CC'd to the professor).

**U-S #1: Sign up and log in ([#38](https://github.com/powr-soen-490/powr/issues/38))**

* **Approved**, no comments.

**U-S #2: Invite a kitchen manager with limited permissions ([#114](https://github.com/powr-soen-490/powr/issues/114))**

* **Approved.** We also walked him through each page of the dashboard:
  * **Dashboard:** All good. He liked the week/month/year filter on cost avoided. **Approved**
  * **Recommended orders:** He'd like to see previous weeks' orders to compare price changes, for example, the line total showing +/- a percentage from the previous order, or a new column for it. He'd also like a notification when an ingredient goes down in price. **Approved**
  * **Forecast:** Likes our idea. **Approved**
  * **Menu mapping:** The same ingredients are used across different plates, so he'd like to create sub-recipes or sides that act as ingredients (homemade foods like feta and tzatziki). Items like soda don't need to be mapped. **Approved**
  * **Inventory & vendors:** Nice, clean layout. **Approved**
  * **Settings:** **Approved**

**U-S #3: Connect the restaurant's Toast POS ([#10](https://github.com/powr-soen-490/powr/issues/10))**

* **Approved**

**U-S #4: Import Toast menu and sales history ([#52](https://github.com/powr-soen-490/powr/issues/52))**

* **Approved**

**U-S #5: Recipe builder ([#60](https://github.com/powr-soen-490/powr/issues/60))**

* **Approved**

### Action Items

* Add the `stakeholder sign-off` label and a sign-off comment to issues #38, #114, #10, #52 and #60 *(Daniel)*, by **November 17**
* Close the review and sign-off issue ([#22](https://github.com/powr-soen-490/powr/issues/22)) *(Daniel)*, by **November 17**
* Release 1 notes: *(Maria)* by **November 17**

## Meeting 8: Dashboard improvement based on stakeholder
* **Date:** November 19, 2026
* **Time:** 8:00 PM – 9:00 PM
* **Attendance:** 4 members (Frontend team)
* **Note taker:** Daniel

### Notes

* Talked about improvement the dashboard for the app (such as adding images and using a similar color palette as the restaurant).
* Suggested some design ideas for the logo.

### Action Items

* Design some logo and update the dashboard.
* Send an email to stakeholder to get feedback on improving the dashboard
* Get some feedback/suggestions from other team members regarding the logo and dashboard.

## Meeting 9: Initial Machine learning talk
* **Date:** November 24, 2026
* **Time:** 7:45 PM – 9:00 PM
* **Attendance:** 4 members (Machine learning team + Gab)
* **Note taker:** Paul

### Notes

* XGBoost documentation
* Number of model to be used (decided to have 1 big model for most and fine tune some specific model for like the top 10 dish)
* Watched a video on using XGBoost (https://www.youtube.com/watch?v=vV12dGe_Fho&t=695s)

### Action Items

* Do research on XGBoost
* Collect Toast sale data (to be used to train model)
* Try to start a model (does not have to be accurate for now, just need to see if it works properly)
