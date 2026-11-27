# Week 3 Build Log text (paste into the Week 3 row)

**Deliverable:** HubSpot pipeline + lifecycle workflows for Paystack's W1 outbound play (newly FCCPC-approved Nigerian digital lenders).

**Screenshots:** https://drive.google.com/drive/folders/1ih3r8mJrtxzFxPrs2-dHDPbk9bNPzirs?usp=sharing
**Context OS (GitHub):** https://github.com/V-OTIN/paystack-gtm-os : context/crm/crm-design.md (stages, pipeline, property dictionary, workflows, test results) and output/campaigns/fccpc-approved-lenders/hubspot-build/ (plain-English build summary, build guide, test records). gtm-system.md step 10 now points to the CRM design.

**The rule (written before building):** a contact becomes an MQL when fit and intent are both true. Fit (from Clay, Week 2 and 2B): the lender's route is Ready for review (FCCPC approved, verified domain, not excluded, no Paystack on site), the contact is a champion or economic buyer, and the email is on the lender's domain. Intent: the SDR classes their reply to the W1 sequence as Interested.

**Pipeline (buyer-led), Paystack Lenders (W1), NGN:** Discovery held 20% → Technical evaluation 40% → Commercials 60% → Compliance and activation 80% → Closed won 100% / Closed lost 0%. No automatic deal amount: Paystack prices per transaction, so sales sets it from the buyer's own volume.

**Workflow 1, Interested reply → MQL:** trigger Reply class = Interested and Lifecycle = Lead. Meets criteria → MQL, owner assigned, email task due in 1 business day. Doesn't meet → stays Lead, Unqualified. Needs review → review segment. Blank fit → set to Needs review (never guessed). Customers can't enrol. Re-enrolment off.

**Workflow 2, SQL → deal:** sales sets SQL → deal at Discovery held, owned and associated, task to confirm the amount → contact moves to Opportunity.

**Tests (4 test contacts at real W1 lenders, example.com emails):** Letshego (fits) → MQL with owner and reply task, then set to SQL by hand → deal at Discovery held with an amount task, contact set to Opportunity (run log: all steps Success). Creditville (Paystack already on site) → stayed Lead, Unqualified. Secucash (no website data) → Needs review. Branch (existing Paystack customer) → not enrolled, stayed Customer.

**Not this week:** the internal notification to the owner (the task covers the hand-off for now). Clay → HubSpot write-back (the Clay trial is off; the ICP data was imported from the Week 2B results). The n8n reply classifier sets Reply class from Week 4.
