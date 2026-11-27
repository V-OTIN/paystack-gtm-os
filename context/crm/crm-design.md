# Paystack CRM design (HubSpot, Week 3)

**What this is:** the CRM Design Workbook (Treford Week 3) filled in for Paystack's W1 outbound motion. It sets the lifecycle stages, the deal pipeline, the property dictionary, the two workflows and the test plan. Build steps: [hubspot-build-guide.md](../../output/campaigns/fccpc-approved-lenders/hubspot-build/hubspot-build-guide.md).
**Built from:** [icp.md](../icp/icp.md), [personas.md](../icp/personas.md), [gtm-system.md](../docs/gtm-system.md) steps 9 and 10, [W1 workflow spec](../../output/campaigns/fccpc-approved-lenders/workflow-spec.md), [Week 2B routing](../../output/campaigns/fccpc-approved-lenders/audience-workflow/README.md).
**INFERRED** = a design choice, not a fact about Paystack's real CRM. This is a bootcamp build, not Paystack's CRM. Win % values are estimates until there are closed deals to check them against.
**Status:** v1, 2026-11-27. Decisions marked CONFIRM are waiting for Valentine's sign-off.

---

## 1. The motion

| Decision | Answer |
|---|---|
| Company or product | Paystack: online and in-person payments, payouts and customer verification for businesses in Africa [company.md] |
| Target account | Nigerian digital lenders newly approved on the FCCPC register, with a verified website, not on the exclusion list (competitors, named Paystack customers, Paystack-owned), and no Paystack on their site [W1 spec, Week 2B] |
| Relevant buyer | Champion: CTO, Head of Engineering, Lead Developer (owns the integration). Economic buyer: CEO at founder-led lenders, or the finance lead (signs off cost and collections) [personas.md, W1 spec] |
| Qualifying event | A reply to the W1 sequence that the SDR classes as **Interested** (Reply class). This is outbound, so fit is known before the reply; the reply is the intent |
| What makes a lead qualified | **Fit** (who they are, set by Clay before outreach): company route is Ready for review, the contact is a champion or economic buyer, and the work email is on the lender's verified domain. **Intent** (what they did): Reply class = Interested. Both must be true |
| Handoff | The contact owner (Paystack SDR, INFERRED) replies within 1 business day and offers a discovery call. Sales confirms SQL after that call |

## 2. Lifecycle stages

HubSpot default stages. Automatic updates only move a stage forward, so a Customer never drops back to Lead when new activity arrives; Workflow 1 also only enrols contacts that are still Lead.

| Stage | Evidence to enter | Who owns it | Next action |
|---|---|---|---|
| Lead | Contact loaded from Clay (Send Ready, in the W1 sequence) or imported | GTM engineer (Valentine) until a reply | Sequence runs; SDR reads replies |
| MQL | ICP fit = Meets criteria + Reply class = Interested (set by Workflow 1) | Contact owner (SDR) | Reply and offer a discovery call within 1 business day |
| SQL | Sales confirms on the discovery call: a real collections or payout need, the decision maker is known, and a next step is agreed (set by hand) | Sales (deal owner) | Workflow 2 opens the deal |
| Opportunity | A deal is created in the Paystack Lenders pipeline and associated (set by Workflow 2) | Deal owner | Work the pipeline stages |
| Customer | Deal closed won | Account owner (INFERRED) | Customer handoff; add to the suppression list so outbound never contacts them again |

## 3. Pipeline: Paystack Lenders (W1)

Stages are named after what the buyer has done. Currency NGN. Win % INFERRED.

| Deal stage | Win % | Evidence to enter (the buyer has...) | Information required | Next step |
|---|---|---|---|---|
| Discovery held | 20% | Talked through how they collect repayments and send loans today, and what hurts | Current gateway, products needed (collections, transfers, virtual accounts, BVN lookup), decision maker | Buyer's tech team looks at the API |
| Technical evaluation | 40% | Had their tech team open a test account or review the API docs | Integration owner named | Buyer asks for pricing |
| Commercials | 60% | Is reviewing a pricing proposal | Amount (from the buyer's own stated monthly volume, never guessed), expected close date | Buyer agrees terms |
| Compliance and activation | 80% | Submitted their business documents for a live account (INFERRED) | Compliance contact | Account goes live |
| Closed won | 100% | Live account activated and first live transaction processed (INFERRED) | Amount, close date, account owner | Customer onboarding and handoff |
| Closed lost | 0% | Said no, chose another provider, or went quiet under the policy below | Closed lost reason | Revisit on the next signal |

**Quiet-deal policy (INFERRED, CONFIRM):** 3 follow-ups over 21 days with no answer, then Closed lost with reason "No response". The account re-enters outbound on a new signal or after 90 days (gtm-system.md step 9).

**Amount rule:** Paystack prices per transaction, so a deal's value depends on the buyer's volume. No amount is set by the workflow. Sales enters it at Commercials from what the buyer said (CLAUDE.md: never invent numbers).

## 4. Property dictionary

| Property | Object | Type and allowed values | Who writes it | Used for |
|---|---|---|---|---|
| ICP fit | Contact | Dropdown: Meets criteria, Doesn't meet criteria, Needs review | Clay (Week 2 and 2B data; CSV import while the Clay trial is off). Workflow 1 writes Needs review only when it is blank | Workflow 1 branch, Needs review segment, report |
| ICP reason | Contact | Single-line text | Clay (same as ICP fit) | MQL notification; why a record did or didn't qualify |
| Reply class | Contact | Dropdown: Interested, Referral, Not now, Already a customer, Using a competitor, Not a fit, Unsubscribe, Out of office, Objection (gtm-system.md step 9) | The SDR by hand now; n8n reply classifier from Week 4. If both write, the person wins | Workflow 1 trigger |
| W1 Persona | Contact | Dropdown: Champion, Economic buyer | Clay | Fit rule; who gets which angle |
| FCCPC S/N | Company | Number | Clay (FCCPC register) | Matching back to the Clay table |
| W1 Route | Company | Dropdown: Ready for review, Needs research, Drop: already on Paystack | Clay Week 2B workflow | Fit rule |
| W1 Gateway status | Company | Dropdown: competitor, none_detected, paystack, no_data | Clay Week 2B workflow (BuiltWith) | Cell, angle, displacement flag |
| W1 Cell | Company | Dropdown: A, B, C, D | Clay Week 2B workflow | Which copy angle the account got |
| Lifecycle stage, Contact owner, Lead status | Contact | HubSpot defaults | Workflows and sales | Stage, ownership, Unqualified flag |
| Deal stage, Amount, Close date, Closed lost reason | Deal | HubSpot defaults | Workflow 2 and the deal owner | Pipeline and loss reporting |

Personal facts sit on the contact, company facts on the company, sale facts on the deal. ICP fit lives on the contact but its reason names the company facts behind it.

## 5. The ICP fit rule (contact)

| ICP fit | When |
|---|---|
| Meets criteria | Company W1 Route = Ready for review, AND W1 Persona is Champion or Economic buyer, AND the work email is on the lender's verified domain |
| Doesn't meet criteria | Company W1 Route = Drop: already on Paystack, OR the company is on the exclusion list (named customer, competitor, Paystack-owned), OR the title is neither persona |
| Needs review | Company W1 Route = Needs research (no website data), OR the email domain differs from the verified lender domain (Week 2: Koins, Dot), OR any of the above is unknown |

## 6. Workflows

### Workflow 1: Paystack W1 · Interested reply → MQL (contact-based)

| Part | Answer |
|---|---|
| Trigger | Filter: Reply class is Interested AND Lifecycle stage is Lead. Customers, MQLs and later stages never enrol |
| Evidence | ICP fit (set before outreach, so no wait step is needed) |
| Qualified path | Meets criteria: Lifecycle stage = MQL; rotate to owner (no overwrite); task "Reply to [First name] and offer a discovery call", due in 1 business day, assigned to the contact owner; internal notification with the ICP reason |
| Other paths | Doesn't meet criteria: Lead status = Unqualified, stays Lead, reason already saved. Needs review: no change; the W1 · Needs review segment shows it and a person decides. Existing customer: never enrols (trigger needs Lead) |
| Re-enrolment | Off. A second Interested reply does not create a second task |
| Failure path | ICP fit blank (Clay never wrote it): the None met branch sets ICP fit = Needs review, so it lands in the review segment instead of being guessed |

### Workflow 2: Paystack W1 · SQL → deal (contact-based)

| Part | Answer |
|---|---|
| Trigger | Filter: Lifecycle stage is Sales qualified lead |
| Actions | Create deal "[Company name] · Paystack W1" in Paystack Lenders (W1) at Discovery held, owner = contact owner, associated with the contact and company, no amount. Task "Confirm monthly volume and set the Amount", due in 2 business days. Then Lifecycle stage = Opportunity |
| Re-enrolment | Off, so one SQL makes one deal |
| Failure path | No company associated: the deal is still created on the contact, and the task tells the owner to associate it |

## 7. Test plan (4 test records)

Test contacts are made-up people with example.com emails at real W1 lenders, so no personal lead data goes into HubSpot or the repo. Company facts come from the Week 2B Clay results. File: [test-records.csv](../../output/campaigns/fccpc-approved-lenders/hubspot-build/test-records.csv).

| Test | Record | Expected result | Actual result | Evidence |
|---|---|---|---|---|
| Meets the criteria | Test Champion at Letshego (Ready, cell D, no gateway) | MQL, owner set, reply task due next business day (notification step skipped this week) | Passed 2026-11-27: moved to MQL, owner Valentine, task "Reply to Test and offer a discovery call" due Mon 30 Nov 8:00 AM | 09a-letshego-mql.png |
| Doesn't meet the criteria | Test Champion at Creditville (Paystack on site) | Stays Lead, Lead status Unqualified, reason saved | Passed: stayed Lead, Lead status Unqualified, no owner, no task | 09b-creditville.png |
| Key field missing | Test Champion at Secucash (no BuiltWith data) | Stays Lead, ICP fit Needs review, in the review segment | Passed: enrolled, took the Needs review branch, stayed Lead, no owner, no task | 09c-secucash.png |
| Existing customer | Test contact at Branch (named Paystack customer), stage Customer | Not enrolled; stays Customer | Passed: stayed Customer, absent from the enrollment history (3 enrolled: Letshego, Creditville, Secucash) | 09d-branch.png, 09e-enrollment-history.png |
| SQL to deal | Letshego test contact set to SQL by hand | Deal at Discovery held, owned, associated, task to confirm amount; contact = Opportunity | Passed 2026-11-27: deal "Letshego · Paystack W1" in Paystack Lenders (W1) at Discovery held, owner Valentine, no amount or close date, associated with contact and company; task "Confirm monthly volume and set the Amount" due Tue 1 Dec 8:00 AM; run log shows Lifecycle Stage set to Opportunity (all steps Success). A manual edit 2 minutes later reset the stage to SQL; re-enrolment is off, so the workflow did not re-run (no duplicate deal). Stage corrected by hand | 10a-workflow2-run-log.png, 10b-letshego-deal.png |

## 8. Open decisions (CONFIRM)

1. The SDR owner is Valentine for the build. In a real setup this would be a named Paystack rep.
2. The quiet-deal policy (3 follow-ups over 21 days).
3. Win % values and the Compliance and activation / Closed won definitions (based on how a Paystack account goes live; not in the research).
4. The Clay → HubSpot connection is on hold while the Clay trial is off; the ICP data comes in by CSV import from the Week 2B results until then.
