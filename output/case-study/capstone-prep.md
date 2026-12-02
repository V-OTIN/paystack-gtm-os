# Capstone Prep: Paystack W1 GTM System

Week 5 pack for Valentine. Case study live at https://paystack-gtm-case-study.vercel.app. Deadline Thu 3 Dec, 11:59 PM WAT. Demo day Sat 5 Dec, 10:00 AM WAT.

## 1. The whole system in one minute

Say this out loud until it feels natural:

"Paystack sells payments to Nigerian businesses. Big companies don't sign up on their own, so they need outbound. I looked for the moment a company most needs payments, and found it: when a digital lender gets approved by the FCCPC, Nigeria's consumer protection regulator. A newly approved lender has to start paying out loans and collecting repayments, which is exactly what Paystack does.

So I built a system that takes the FCCPC's public list of approved lenders, checks each one in Clay (do they have a website, are they already a Paystack customer or a competitor, what payment gateway do they use), finds two people at each good lender, finds and checks their emails, then sends every contact to n8n. n8n scores and routes each one into hot, other or review and logs it in a Google Sheet. HubSpot holds the pipeline: an interested reply becomes a qualified lead, and a sales-qualified lead becomes a deal automatically.

From 45 lenders I tested, I ended up with 8 people ready to email, for 75 Clay credits."

## 2. Words you need to know

| Word | Plain meaning |
|---|---|
| GTM (go-to-market) | How a company finds and wins customers |
| Outbound | Reaching out to companies first (email, LinkedIn), instead of waiting for them |
| ICP (ideal customer profile) | A written description of the companies worth selling to |
| Persona | The type of person you contact (for example a CTO or a CFO) |
| Signal | An event that shows a company may need you now (here: a new FCCPC approval) |
| Context OS | Your GitHub repo of written rules (ICP, personas, facts) that Claude Code reads before building |
| Clay | The tool that finds, enriches and checks companies and people in tables |
| Enrichment | Adding data to a row, like a website, company size or an email |
| Claygent | Clay's AI agent that searches the web for an answer, like a company's website |
| Waterfall | Trying several email-finding providers one after another until one works |
| Audience, segment, Workflow | Clay's always-on version of a table: records, a saved filter, and automatic steps that run on new records |
| Gate | A yes or no check a row must pass to move on (for example "Send Ready?") |
| Cell C and cell D | Two message angles: C = the lender uses a competitor (switch angle), D = no payment gateway found (fresh start angle) |
| fit_score | A number from 0 to 100 from your Clay gates: 85 send-ready, 60 ready but no verified email, 30 not ready |
| Webhook | A web address that waits for data; Clay posts each row to n8n's webhook |
| n8n | The automation tool that receives each row, scores it and writes it to the Sheet |
| Route: hot, other, review | Hot = score 70 or more. Other = below 70. Review = missing data, so a person checks it |
| HubSpot pipeline | The stages a deal moves through, written from the buyer's side |
| MQL and SQL | Marketing-qualified lead (good fit and interested) and sales-qualified lead (sales agrees it's real) |
| Credits | What Clay charges for paid steps. Formulas are free |

## 3. Numbers to remember

| Number | What it is |
|---|---|
| 526 | Lenders on the FCCPC register when you started |
| 45 | Lenders in your test batch |
| 24 | Passed the company gates (website found, not excluded) |
| 21 | Ready lenders after the gateway check (3 competitor, 18 no gateway) |
| 2 | Dropped because they already use Paystack |
| 21 people at 10 lenders | People found |
| 12 | Ready to contact |
| 10 | Emails found |
| 8 | Send-ready (email matches the lender's domain) |
| 75.1 | Clay credits in total (52.1 in Week 2, 23 in Week 2B) |
| 21 of 21 | Contacts routed by n8n (8 hot, 2 other, 11 review) |
| 22 and 17/20 | Signals scored, and the FCCPC signal's winning score |

## 4. Questions faculty may ask you, with answers

**Why this signal and not, say, funding rounds?**
Funding is noisy and public to every competitor. An FCCPC approval is a regulatory moment of need: the lender must start collecting and paying out. It's public, free, and it scored highest on my matrix (17 of 20).

**Why not just email all 526 lenders?**
Most aren't ready. 21 of the 45 had no working website or were excluded. Gates protect the sender's reputation and Paystack's brand, and they keep credits low.

**What does "review" mean, and why are 11 contacts there?**
Review means data is missing, so a person checks it instead of the system guessing. All 11 have no verified email. The next step is a LinkedIn-only route for them.

**What broke, and what did you learn?**
The biggest one: n8n said all 21 runs succeeded, but only 10 rows reached the Sheet at first. Clay sent 15 rows within two seconds and the Google Sheets appends overwrote each other. I caught it by comparing the Sheet to n8n's run history and re-sent the 11 rows one at a time. Lesson: "success" in a tool isn't proof; check the destination. Others: an AI column that guessed, true and false stored as text, and Clay skipping rows with an empty email.

**How would you scale it?**
Schedule a monthly n8n job that snapshots the register and sends only new names to Clay, rate-limit the Clay to n8n step, push hot rows straight into HubSpot, and pick a sequencer.

**Why Claude Code?**
It builds from the written rules in the repo, so specs, Clay guides, n8n workflows and the CRM design all follow the same ICP and facts. It also validates n8n workflows before import.

**Is this approved by Paystack?**
No. It's a bootcamp build. The facts and copy are approved for the bootcamp only, and a real launch would need Paystack's sign-off.

## 5. Screen recording script (about 4 minutes)

Have these tabs open in order before you hit record: the live case study page, the Miro board, the Clay Contacts table, the Clay Workflow, n8n (Paystack W1: Clay to Sheet), the Leads Sheet, HubSpot Deals. Use Loom or Cmd + Shift + 5.

| Time | Show | Say |
|---|---|---|
| 0:00 to 0:30 | Case study page, top | "I'm Valentine. This is a GTM system for Paystack that finds Nigerian digital lenders the moment the FCCPC approves them, and turns them into a routed pipeline." |
| 0:30 to 1:00 | Scroll to the signal section | "Why this signal: a newly approved lender has to start paying out and collecting repayments, which is Paystack's core product. It's public, free and timely." |
| 1:00 to 1:45 | Miro board, as-built chart | Walk the three rows: "Row one qualifies lenders in Clay. Row two finds two people per lender and checks their emails. Row three sends them to n8n, routes them, and hands off to HubSpot." |
| 1:45 to 2:30 | Clay Contacts, then the Workflow | "These are the 8 send-ready contacts. Every column is a gate. This Workflow is live: when a new lender joins the segment, it checks their payment gateway automatically." Don't show names close up. |
| 2:30 to 3:15 | Click run on one Clay HTTP API cell, then n8n Executions, then the Sheet | "I send one row. n8n receives it, checks the fields, scores it and writes it to the Sheet with a route and a reason." Point at the new row. Note: re-running a row adds a second copy; delete it afterwards. |
| 3:15 to 3:45 | HubSpot Deals board | "The pipeline is written from the buyer's side. An interested reply makes the contact an MQL with an owner and a task; SQL creates the deal." |
| 3:45 to 4:00 | Case study page, results | "From 45 lenders: 8 ready to email for 75 Clay credits. The biggest lesson: n8n said success, but parallel writes lost rows. Always check the destination. Thanks." |

## 6. Live demo plan (10 minutes, if picked)

1. **1 min:** the one-minute pitch (section 1), case study page on screen.
2. **2 min:** the Miro as-built chart, row by row.
3. **3 min:** Clay. Contacts table gates, then the live Workflow.
4. **2 min:** the live run: one Clay row to n8n to the Sheet (as in the recording).
5. **1 min:** HubSpot pipeline.
6. **1 min:** what broke and what's next.

Backup if anything fails live: show the n8n Executions tab and the screenshots on the case study page.

## 7. Questions for the Q&A form (about the build)

1. My n8n workflow reported every run as a success while parallel Google Sheets appends silently overwrote each other. What do you use in production to log or upsert rows safely when Clay sends bursts: a rate limit, a queue, or a different store?
2. For a registry-diff signal like the FCCPC list, would you schedule the monthly snapshot and diff in n8n, in Clay, or somewhere else, and how do you stop already-contacted companies from re-entering?
3. 11 of my 21 contacts had no verified email. What recovery routes work best in practice: LinkedIn-only sequences, other providers, or dropping them?
4. When should a GTM engineer use Clay Workflows and Audiences instead of n8n, now that Clay can automate on its own?
5. How do you estimate Clay credit cost before scaling from a 45-row test to a full list of 500+?
6. For cold outbound to Nigerian companies, which sequencers and domain setups hold up best on deliverability, and what should we know about Nigeria's data protection rules (NDPA) before sending?
7. What reply and meeting rates count as good for a signal-led enterprise fintech campaign, so we know what to measure against?

## 8. Questions for Bolaji, Oyin, Imran, Sandra and the Treford team

1. **Opportunities after the bootcamp.** Does Treford have hiring partners or a talent pipeline for graduates, such as internships, contract projects or referrals, and what's the best way for Cohort 1 to be considered?
2. **What gets someone hired.** When you recommend a GTM engineer to a company, what do you look for in their portfolio and case study, and what would make ours stand out?
3. **Clay community and certification.** What's the best way to get involved with Clay's community and expert programs after the bootcamp, and does Treford have a relationship with Clay that graduates can use, for example credits, certification support or introductions?
4. **Tools after the trials end.** Our Clay, n8n and HubSpot trials are ending. Are there alumni discounts, extended trials or partner credits so we can keep our systems running for interviews and demos?
5. **Future programs.** Will Cohort 1 get early access or discounts on future Treford programs, advanced tracks or other bootcamps?
6. **First-cohort benefits.** Are there benefits planned specifically for Cohort 1, such as featured case studies, verified certificates, testimonials or priority for teaching assistant roles?
7. **Giving back.** How can we be of service to Treford: mentoring or supporting Cohort 2, being a TA, contributing templates or case studies to the starter kit, or speaking at sessions?
8. **The alumni network.** How will the community and alumni network work after 12 December: a channel, events, a job board, peer reviews of each other's builds?
9. **Ongoing help.** If we land an interview or a client project, can faculty review our work or give feedback, and is there a way to ask for a referral or testimonial?

## 9. Submission checklist (by Thu 3 Dec, 11:59 PM WAT)

- [ ] Case study form: link https://paystack-gtm-case-study.vercel.app, and say yes to the live demo
- [ ] Build Log, Week 5 row: the same link plus a short note
- [ ] Q&A form: paste questions from sections 7 and 8 (pick the 5 to 8 you care about most)
- [ ] Optional: screen recording (section 5), linked in the Build Log
- [ ] Clay certification for the LMS by Sat 12 Dec
