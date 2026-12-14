### Project Budget & Cost Estimates

These estimates are very realistic and also with buffers with a "worst case" estimate. This is because our infrastructure is planned around free developer and student tiers (e.g., GitHub Student Developer Pack, free-tier hosting, and cloud credits) to minimize unnecessary expenses and remain well within the expected course budget limit (of $200). 

| Resource / Service | Purpose | Estimated Monthly Cost | Free Tier / Student Grant Provider | Actual Projected Cost (8 Months) |
| :--- | :--- | :--- | :--- | :--- |
| **Backend & Web Hosting** | Hosting application API and backend services | ~$7.00 / month | Render / Azure for Students / Railway free credits | $0.00 |
| **Database Instance** | Relational DB for storing menu mappings, user accounts, and cached sales logs | ~$10.00 / month | Supabase / Neon Serverless Postgres (free tiers up to 500MB) | $0.00 |
| **Model Compute** | Periodic batch time-series model execution and evaluation | ~$10.00 / month | Local developer workstations / Google Colab free tier | $0.00 |
| **POS API Access** | Toast API and dev sandbox access | ~$25.00 / month | Partner sandbox / Stakeholder credentials (Mykonos Grill) | ~$200.00 |
| **Custom Domain & SSL** | Web domain and SSL certificate for production deployment | ~$15.00 (annual) | Namecheap (via GitHub Student Developer Pack) / Cloudflare SSL | ~$15.00 |
| **Contingency / Staging Buffer** | Reserve for excess bandwidth, compute spikes, or test deployment | ~$5.00 / month | Self-funded / Team reserve | ~$40.00 |
| **Total Estimated Spend** | | | | **~$255.00** |

This is subject to change, but it is a very conservative estimate and will likely be in the lower end.

*(Note: In accordance with course guidelines, original itemized receipts and corresponding credit card statements will be preserved for all project purchases to ensure eligibility for course reimbursement.)*

---

### Actual infrastructure spend (Release 1)
* **Hosting, database, CI:** $0. Vercel, Render and Neon are on free tiers, and GitHub Actions is free for this repository.
* **Toast API access:** paid by the stakeholder (Mykonos Grill upgraded their Toast subscription to enable API access), so $0 to the team.
* **Domain:** not purchased yet; staging uses the free `vercel.app` and `onrender.com` domains.

### Labour estimate
Student time is unpaid, but we estimate what the same work would cost if a contractor did it, using the ideal hours written in our issues.

**Formula:** ideal hours × $50/h (junior contractor rate, our assumption) + 15% overhead for meetings, stakeholder communication, code review and project management + infrastructure ($0).

| Period | Ideal hours | Labour | Overhead (15%) | Total |
|---|---|---|---|---|
| Iteration 1 | 19 | $950 | $142.50 | $1,092.50 |
| Iteration 2 | 48 | $2,400 | $360.00 | $2,760.00 |
| Iteration 3 | 36 | $1,800 | $270.00 | $2,070.00 |
| Iteration 4 | 57 | $2,850 | $427.50 | $3,277.50 |
| **Release 1** | **160** | **$8,000** | **$1,200.00** | **$9,200.00** |
| Iteration 5 (Release 2) | at least 75 | at least $3,750 | at least $562.50 | **at least $4,312.50** |
| Iteration 6 (Release 2) | at least 77 | at least $3,850 | at least $577.50 | **at least $4,427.50** |

Ideal hours are estimates, not hours actually worked, so this is a lower bound. Sources: [Release 1 notes](https://github.com/powr-soen-490/powr/releases/tag/Release1), [Iteration 5 notes](https://github.com/powr-soen-490/powr/releases/tag/Iteration5). Iteration 5's 75 hours are the estimated tasks closed (U-S #5 tasks 17 h, U-S #8 19 h, Dashboard v2 UI 30 h, design spike 6 h, invite backend 3 h); the spikes #51 and #185 and the clean-up #194 had no estimate in their issue, so the real cost is higher. Iteration 6's 77 hours are the estimated tasks closed (forecast model #183 16 h, forecast job #202 14 h, Dashboard v3 tasks #240 10 h, #241 27 h and #244 10 h); the chores, the access requests and the landing page had no ideal time in their issue, so here too the real cost is higher. Source: [Iteration 6 notes](https://github.com/powr-soen-490/powr/releases/tag/Iteration6).

### Actual infrastructure spend (Release 2 so far)
Still $0: hosting, database and CI stay on free tiers, and the forecasting baselines run on our own computers. The scheduled forecast worker added in Iteration 6 ([PR #251](https://github.com/powr-soen-490/powr/pull/251)) needs a paid Render background-worker plan to run on staging; until we decide to pay for it, staging has no scheduled forecasts.

**Release 2 projection:** Iteration 5 alone already reached 75+ ideal hours because work planned for Iterations 6 and 7 was done early. At our Release 1 average of about 40 ideal hours per iteration, each Release 2 iteration costs about **$2,300** (40 h × $50 + 15%); four iterations would come to about **160 ideal hours, or $9,200**. The stories planned for Release 2 are in [[Iterations and Releases]].
