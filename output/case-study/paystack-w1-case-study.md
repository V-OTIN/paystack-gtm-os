# Finding Paystack's next lending customers the day they get licensed

**A GTM engineering case study: a signal-led outbound system for Paystack, built in five weeks with Claude Code, Clay, HubSpot and n8n.**

Valentine Adegboyegun · Treford GTM Engineering Bootcamp, Cohort 1 · December 2026

> Built as a bootcamp project for Paystack's outbound motion. It is not an official Paystack system, and Paystack has not approved the facts or copy. Contact data stays in Clay and is not shown here.

---

## The company and the problem

**Paystack** is a Lagos-founded payments company, owned by Stripe since October 2020. It helps businesses in Africa accept payments online and in person, pay out, bill recurrently and verify customers, with per-transaction pricing and no monthly fee. It is live in Nigeria, Ghana, Kenya, South Africa and Côte d'Ivoire. ([company research](https://github.com/V-OTIN/paystack-gtm-os/blob/main/context/docs/research/company.md))

Small businesses can start accepting payments on their own "in just 30 minutes" (Paystack's own words), so they don't need outbound. Mid-market and enterprise companies do: they have bigger volumes, more stakeholders and an incumbent provider to displace. I scoped the system to **Nigerian mid-market and enterprise**.

**The GTM challenge:** find the right companies at the moment they need payments infrastructure, not months later when they've already chosen a provider, and do it without a sales team hand-checking hundreds of names.

## ICP and signals

**Who we target.** I built a five-layer ICP from public research. Fintech came out on top with 4 of 4 evidence points:
- a dedicated Paystack fintech page
- 11 named Nigerian fintech customers, including Renmoney, Carbon, FairMoney and PiggyVest
- customer quotes tying Paystack to core workflows (loan collections, payouts, KYC)
- fintech was the most active Nigerian sector in Q3 2026, with 47 deals worth $230.2M

([ICP](https://github.com/V-OTIN/paystack-gtm-os/blob/main/context/icp/icp.md), [market research](https://github.com/V-OTIN/paystack-gtm-os/blob/main/context/docs/research/market.md))

**The signal: newly approved digital lenders on the FCCPC register.** Every digital lender in Nigeria needs approval from the Federal Competition and Consumer Protection Commission. A newly approved lender has to start disbursing loans and collecting repayments, which is exactly what Paystack's collections and transfers products do. The register is public, it updates as lenders are approved, and it had 526 entries when I started.

**Why this signal.** I scored 22 candidate signals on a signal matrix. FCCPC approvals scored highest (17 of 20):
- it's public and free
- it's timely, because the approval is the moment of need
- it matches products on both sides of a lender's money flow
- the same "registry diff" pattern also covers betting licences, so one build can serve several plays

([signal matrix](https://github.com/V-OTIN/paystack-gtm-os/blob/main/context/icp/signal-matrix.md))

**Who we contact.** Two people per lender, staggered rather than in parallel:
- the **champion**: CTO or Head of Engineering, who owns the integration
- the **economic buyer**: CEO, CFO or Head of Finance, who owns cost and risk

## The system

![As-built whiteboard of the Paystack W1 system](WHITEBOARD-IMAGE)

*Whiteboard: [Paystack GTM System on Miro](https://miro.com/app/board/uXjVEOwCk1Y=/). The original design sits on the left and the system as built on the right.*

The system runs in three stages:

**1. Signal to qualified lenders (Clay)**
- **Context OS.** A GitHub repo holds the ICP, personas, positioning, signal matrix, approved facts and workflow spec. Claude Code reads it before building anything, so every step follows the same written rules.
- **FCCPC register.** The register is imported into Clay, one row per lender.
- **Website and exclusions.** A Claygent (Clay's AI web agent) finds each lender's website. A lookup removes competitors and existing Paystack customers.
- **Audience and Workflow.** Qualified lenders sit in a Clay Audience segment. A published Workflow checks each lender's website for a payment gateway (BuiltWith) and routes it:
  - **Cell C:** a competitor's gateway is on the site, so the angle is displacement.
  - **Cell D:** no gateway is visible, so the angle is greenfield.
  - **Drop:** the lender already uses Paystack.
  - **Needs research:** there's no data.

  New lenders that join the segment are checked automatically.

**2. People, emails and the send gate (Clay)**
- Clay finds senior people at each ready lender. Formulas label each person as a champion or economic buyer and keep the top one of each per lender.
- An email waterfall tries several providers and validates each result.
- A final gate checks that the email matches the lender's real domain. Only rows that pass are **send-ready**.

**3. Automate, route and hand off (n8n, Google Sheets, HubSpot)**
- **Clay → n8n.** An HTTP API column posts each contact to an n8n webhook. n8n checks the fields and routes on a fit score:
  - **hot:** 70 or higher
  - **other:** below 70
  - **review:** a missing email, company or score. The workflow never scores on a guess.
- **Google Sheets.** Every row is logged with its route and the reason.
- **HubSpot.** A buyer-led pipeline (Discovery held → Technical evaluation → Commercials → Compliance and activation → Closed) and two lifecycle workflows:
  - an **Interested reply** with a good ICP fit makes the contact an **MQL**, assigns an owner and creates a reply task due the next morning
  - when sales moves a contact to **SQL**, a **deal** is created automatically
- **Reply triage (prototype).** An n8n workflow sorts replies into interested, unsubscribe or review. It logs each one, alerts Slack and creates the HubSpot contact.

## The build

| Layer | What I built | Link |
|---|---|---|
| Context OS | ICP, personas, positioning, signal matrix, W1 workflow spec with approved copy (3 emails, 2 LinkedIn DMs) | [GitHub repo](https://github.com/V-OTIN/paystack-gtm-os) |
| Clay tables | Workbook "V1: Paystack · W1 FCCPC Approved Lenders": Exclusions, Lenders (526), Contacts (21) | [Build summary](https://github.com/V-OTIN/paystack-gtm-os/blob/main/output/campaigns/fccpc-approved-lenders/clay-build/build-summary.md) |
| Clay Audience and Workflow | Segment "W1 · Lenders to enrich," Workflow "W1 · Lender gateway check and routing" (published) | [Build summary](https://github.com/V-OTIN/paystack-gtm-os/blob/main/output/campaigns/fccpc-approved-lenders/audience-workflow/build-summary.md) |
| HubSpot | Pipeline "Paystack Lenders (W1)," Workflow 1 (Interested reply → MQL), Workflow 2 (SQL → deal) | [CRM design](https://github.com/V-OTIN/paystack-gtm-os/blob/main/context/crm/crm-design.md) |
| n8n | "Paystack W1: Clay to Sheet" (published), "Paystack replies: classify and route" (prototype) | [Workflow JSON](https://github.com/V-OTIN/paystack-gtm-os/blob/main/n8n/clay-to-sheet.json) |
| Whiteboard | Design and as-built system side by side | [Miro board](https://miro.com/app/board/uXjVEOwCk1Y=/) |

SCREENSHOTS: Clay Contacts table, Audience segment and Workflow, HubSpot pipeline, n8n canvas, Leads Sheet.

## What worked and what broke

### The funnel, with real numbers

| Stage | Count |
|---|---|
| FCCPC register rows imported | 526 |
| Test batch | 45 |
| Passed company gates (website found, not excluded) | 24 |
| Ready lenders after the gateway check | 21 (3 competitor, 18 no gateway) |
| Dropped: already on Paystack | 2 |
| People found | 21 at 10 lenders |
| Ready to contact (chosen champion or buyer) | 12 |
| Emails found | 10 |
| Send-ready (email matches the lender's domain) | 8 |
| Rows through n8n | 21 of 21 succeeded: 8 hot, 2 other, 11 review |

**Cost:** 75.1 Clay credits in total:
- Week 2 tables: 52.1 (Claygent 7.3, BuiltWith 23, company enrichment 7, email waterfall 14.8)
- Week 2B Audience Workflow: 23
- Formulas, lookups, HubSpot and n8n: nothing

**What worked**
- **Test small, then scale.** Every paid column ran on a few rows first. The test batch of 45 kept credit spend to 75 instead of the roughly 980 one careless "run all" would have cost.
- **Gates beat guesses.** Each stage has a written true or false gate. Missing data goes to review with the reason, so nothing is scored or emailed on a guess. That's why 11 contacts without emails sit in review instead of being lost.
- **The exclusions list paid off immediately.** It caught a Paystack customer (Branch) and a Paystack-owned company before any outreach. The gateway check caught two more lenders already on Paystack.
- **Tables to test, Audiences to run.** The Week 2 table logic moved unchanged into a published Clay Workflow that will qualify next month's new lenders on its own.
- **Claude Code as the builder.** It wrote the workflow specs, Clay build guides, n8n JSON and CRM design from the Context OS, and checked each n8n workflow before import.

**What broke, and how I fixed it**
- **The AI guessed.** Claygent called a dead domain "high confidence." I tightened the prompt and added a manual override column.
- **Booleans stored as text.** Clay formulas stored true and false as text, so the logic broke. I now compare `String(x) === "true"` everywhere.
- **The email waterfall stopped after one provider.** It needs its own auto-run switched on.
- **Clay skipped rows with an empty email** ("Some inputs missing"). I made only fit_score a required input, so n8n receives those rows and routes them to review.
- **n8n couldn't find the Sheet tab** ("Sheet with ID Leads not found"). The node was set to "From list" with a typed name. Switching it to "By Name" fixed it.
- **Parallel writes lost rows.** Clay sent 15 rows within two seconds. n8n reported every run as a success, but the simultaneous Google Sheets appends overwrote each other and only 10 of the 21 real rows landed. I found it by checking the Sheet against n8n's run history and re-sent the 11 missing rows one at a time.
- **A manual edit undid an automation.** In HubSpot, setting the stage by hand reset a stage the workflow had just moved. Re-enrolment was off, so no duplicate deal was made, and I corrected the stage by hand.
- **Clay's free plan has no sharing**, so the Clay builds are shown through screenshots and Loom walkthroughs.

## What I'd do next

1. **Launch the sequence.** Pick a sequencer, load the 8 send-ready contacts with the approved copy, and run an inbox placement test first.
2. **Make the signal always-on.** Schedule a monthly n8n job that snapshots the FCCPC register and sends only the new names to Clay. That turns the backlog into a real timing trigger.
3. **Close the loop into HubSpot.** Push hot rows from n8n into HubSpot automatically, and swap the keyword reply sorter for an AI classifier that sets the Reply class property, which triggers the MQL workflow.
4. **Recover the review pile.** Send the 11 contacts without an email down a LinkedIn-only route instead of dropping them.
5. **Reuse the pattern.** The same registry-diff build covers betting licences (NLRC, LSLGA) with only the source changed.
6. **Get the facts approved.** The approved claims and the single proof name (Renmoney) are approved for the bootcamp only. A real launch needs Paystack to sign them off.
