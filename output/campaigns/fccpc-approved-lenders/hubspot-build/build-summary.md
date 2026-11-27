# What we built in HubSpot for Week 3, in plain English (W1 FCCPC approved lenders)

Built 27 Nov 2026 for the Week 3 brief: a buyer-led deal pipeline and lifecycle workflows that move a contact forward by a written rule, tested on records that should and should not qualify. Built by hand in HubSpot (14-day Professional trial, account "GradPath", currency NGN), guided step by step from Claude Code. Design: [crm-design.md](../../../../context/crm/crm-design.md). Screenshots: [Google Drive folder](https://drive.google.com/drive/folders/1ih3r8mJrtxzFxPrs2-dHDPbk9bNPzirs?usp=sharing).

## The idea, like you're 5

Think of HubSpot as a big notebook where a sales team keeps a page for every person and every company they talk to.

- In Week 2 and 2B, Clay was the **detective**. It found the lenders and worked out which ones are a good fit for Paystack.
- In Week 3, HubSpot is the **notebook with rules**. When a good-fit person says "yes, I'm interested", the notebook moves them up a level by itself, gives them to a salesperson, and writes the salesperson a to-do note with a due date. Nobody has to remember to do it.

Two ideas make this work:

1. **Lifecycle stage** is a person's level, like levels in a game: Lead (we're emailing them) → MQL (good fit and said they're interested) → SQL (sales has spoken to them and agrees) → Opportunity (there's a real deal) → Customer. People only go up, never down.
2. **The pipeline** is the deal's journey, told from the buyer's side: what the lender has done, not what we did. Discovery held → Technical evaluation → Commercials → Compliance and activation → Closed won or Closed lost.

## The rule (written before building anything)

A contact becomes an MQL only when **two things are both true**:

- **Fit** (from Clay): the lender is FCCPC approved, has a verified website, isn't excluded, doesn't already use Paystack, and the person is the right buyer (a champion like the CTO, or an economic buyer). This is saved as **ICP fit** = Meets criteria / Doesn't meet criteria / Needs review, with an **ICP reason** in words.
- **Intent**: they replied to our W1 email and the reply was classed as **Interested**.

Good fit but no reply? Not yet. Replied but bad fit? No. It needs both. This is outbound, so there's no demo form. The "hand raise" is the reply.

## What's where in HubSpot

| Thing | Name in HubSpot | Where to find it |
|---|---|---|
| Contact fields | ICP fit, ICP Reason, Reply class, W1 Persona | Settings → Properties → Contact |
| Company fields | FCCPC S/N, W1 Route, W1 Gateway status, W1 Cell | Settings → Properties → Company |
| The pipeline | **Paystack Lenders (W1)** | Deals → pipeline dropdown |
| Review list | **W1 · Needs review** (segment) | Contacts → Segments |
| Workflow 1 | **Paystack W1 · Interested reply → MQL** (ON) | Automation → Workflows |
| Workflow 2 | **Paystack W1 · SQL → deal** (ON) | Automation → Workflows |

## Step by step

1. **Turned on the trial and set the money to naira (NGN).** Paystack's W1 buyers are Nigerian lenders.
2. **Added the fields (properties).** A property is a box on a record's page. We reused two boxes from class practice (ICP fit, ICP Reason) instead of deleting them, because a deleted property's name stays locked for 90 days. We added **Reply class** (9 choices, such as Interested, Not now, Wrong person) and **W1 Persona** on contacts, plus four company boxes that carry the Clay results: FCCPC S/N, W1 Route, W1 Gateway status and W1 Cell.
3. **Built the pipeline.** Six stages, each with a win chance (20%, 40%, 60%, 80%, then 100% won and 0% lost) and a one-line description of what the buyer has done to get there. No automatic deal amount: Paystack charges per transaction, so the value depends on the lender's own volume, and we never make numbers up.
4. **Imported 4 test people.** They're made-up people with example.com emails, but at real W1 lenders, with company facts copied from the Week 2B Clay results. One file created 8 records (4 contacts and 4 companies) and linked each person to their company, with 0 errors. Each one tests a different case:
   - **Letshego**: a good fit (no gateway on its site, cell D). Should qualify.
   - **Creditville**: already uses Paystack. Should not qualify.
   - **Secucash**: Clay had no website data. We don't know, so it should go for a human check.
   - **Branch International**: already a Paystack customer. Should be left alone.
5. **Made the review list.** The segment "W1 · Needs review" shows everyone whose ICP fit is Needs review, so someone checks them by hand. It showed Secucash.
6. **Built Workflow 1, "Interested reply → MQL".** A workflow is a robot that watches the notebook.
   - **It wakes up when:** Reply class = Interested AND Lifecycle stage = Lead. Customers like Branch can never trigger it, and it never runs twice on the same person.
   - **Then it asks one question, "what's their ICP fit?", and takes one of four roads:**
     - **Meets criteria:** move to MQL, give them an owner (Valentine), and create a High-priority task, "Reply to [first name] and offer a discovery call", due the next business day at 8 AM.
     - **Doesn't meet criteria:** stay a Lead and set Lead status to Unqualified.
     - **Needs review:** do nothing, because they're already on the review list.
     - **Blank (no answer):** set ICP fit to Needs review. The robot never guesses.
7. **Tested Workflow 1.** We set Reply class = Interested on all 4 people.
8. **Built Workflow 2, "SQL → deal".** When a salesperson moves someone to SQL (after the discovery call), the robot:
   - creates a deal called "[Company] · Paystack W1" in our pipeline at Discovery held, owned by the contact's owner and linked to the person and their company, with no amount and no close date
   - creates a task, "Confirm monthly volume and set the Amount", due in 2 business days
   - moves the person to Opportunity
9. **Tested Workflow 2** by setting Letshego to SQL by hand, the way a salesperson would.

## The result

| Test | What should happen | What happened |
|---|---|---|
| Letshego (fits, Interested) | MQL, owner, reply task | MQL, owner Valentine, task due Mon 30 Nov 8 AM ✅ |
| Creditville (uses Paystack) | Stays Lead, Unqualified | Lead, Unqualified, no owner, no task ✅ |
| Secucash (no data) | Stays Lead, Needs review | Lead, Needs review, on the review list ✅ |
| Branch (customer) | Not touched | Stayed Customer, never entered the workflow ✅ |
| Letshego set to SQL | Deal, task, Opportunity | Deal "Letshego · Paystack W1" at Discovery held, task due Tue 1 Dec, Opportunity ✅ |

The workflow's own history shows 3 people entered Workflow 1 (Letshego, Creditville, Secucash) and Branch didn't. Workflow 2's run log shows every step as Success.

One hiccup, told honestly: two minutes after Workflow 2 set Letshego to Opportunity, the stage was changed by hand back to SQL (the dropdown was set again on a page that hadn't refreshed). Re-enrolment is off, so the robot didn't run again and no duplicate deal was made. We set it back to Opportunity by hand. The run log is the proof that the workflow did its job.

## Funnel

4 test contacts → 3 enrolled in Workflow 1 → 1 MQL, 1 Unqualified, 1 Needs review → 1 SQL → 1 deal at Discovery held.

## Cost

Nothing. HubSpot is on the free 14-day Professional trial (ends about 4 to 5 Dec), and no Clay credits were used, because the Clay trial has ended and the data came in by CSV.

## Not done this week

- **Clay → HubSpot sync.** The Clay trial is off, so the ICP data was imported from the Week 2B results instead.
- **Setting Reply class automatically.** An n8n reply classifier does this from Week 4. For now, the SDR sets it.
- **An internal notification to the owner.** Skipped for time. The task already hands the lead over.

## Lessons

- **Write the rule before you build.** Every branch in the workflow came straight from the rule in crm-design.md.
- **Test the "no" cases, not just the "yes".** Creditville, Secucash and Branch prove the robot says no correctly, which matters as much as Letshego saying yes.
- **Never let the robot guess.** A blank fit goes to Needs review, and a deal has no amount until the buyer tells us their volume.
- **Re-enrolment off is a safety belt.** It's why a manual mistake didn't create a second deal.
- **Reuse rather than delete in HubSpot.** A deleted property's name stays locked for 90 days.

## Links

- Screenshots: https://drive.google.com/drive/folders/1ih3r8mJrtxzFxPrs2-dHDPbk9bNPzirs?usp=sharing
- Design: [crm-design.md](../../../../context/crm/crm-design.md)
- Build guide: [hubspot-build-guide.md](hubspot-build-guide.md)
- Test records: [test-records.csv](test-records.csv)
- Build Log text: [build-log-text.md](build-log-text.md)
