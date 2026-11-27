# Week 2B: questions you may get, and how to answer them (W1 build)

Short answers you can say out loud. Each one is true of what is in Clay today.

## The big picture

**1. In one sentence, what did you build?**
An Audience segment of FCCPC-approved lenders in Nigeria with a verified website, connected to a published workflow that checks each lender's payment gateway and routes it to Ready for review, Needs research or Drop.

**2. Why move from a table to Audiences?**
Sandra's rule: tables are for testing, Audiences are for running the play again and again. In Audiences each lender is one record, every workflow writes back to that same record, and segments update by themselves as records change.

**3. How does it follow Sandra's SEA framework?**
Segment: "W1 · Lenders to enrich". Enrich: BuiltWith, one data point (the payment gateway on the website). Act: write the route back to each record, and three segments show the destinations.

## The audience and segment

**4. Where did the 45 lenders come from?**
From my Week 2 Lenders table, which is the FCCPC register (the regulator's list of approved digital lenders). I loaded the first 45, the same batch as Week 2, with a small loader workflow that writes each lender to Audiences.

**5. What is the segment's rule?**
W1 Source is "W1 FCCPC register", Country is Nigeria, Domain is not empty, and W1 Excluded is false. 24 of 45 lenders match.

**6. Why do 21 lenders drop out of the segment?**
19 have no confirmed website, and the enrichment needs a website to check. 2 are excluded: Branch is a Paystack customer and Allawee is owned by Paystack. You never pitch a customer or your own company.

**7. What makes the segment "dynamic"?**
It's a saved filter, not a fixed list. Any new lender that meets the rules joins on its own, and the live workflow picks it up.

**8. How do you stop duplicates?**
The loader matches each lender on its FCCPC number (fccpc-S/N), then on its domain, so loading again updates the same record. The workflow writes back by the Audiences record ID, so a result can't land on the wrong lender.

## The enrichment

**9. Why BuiltWith, and why only one enrichment?**
Sandra's brief asks for one enrichment that affects qualification or the next action. The payment gateway on the website decides both: whether we contact the lender at all (not if it already uses Paystack), and which message it gets (the cell in my routing matrix). It costs 1 credit per lender.

**10. Why not use AI (a Claygent) for this step?**
The gateway check is a lookup plus a keyword match. That's deterministic, cheap and repeatable. AI would cost more and could give a different answer on each run. I used a Claygent in Week 2, where judgment was needed: finding the right website.

## The routing

**11. What is the routing rule?**
- Paystack on the site: Drop. They're already a customer.
- Flutterwave, Monnify, Interswitch or Remita: Ready for review, cell C. A competitor is in place, so the angle is a peer comparison.
- No gateway visible: Ready for review, cell D. Most likely app-first lenders, so the angle is a lighter peer pattern.
- BuiltWith has no data: Needs research. A person checks the site.

**12. What are cells C and D?**
The routing matrix in my workflow spec crosses two things: whether the lender is new to the register or a backlog entry, and its gateway. All 45 here are backlog, so they land in C (competitor) or D (none detected). Newly approved lenders would land in A or B.

**13. Why a separate "Needs research" route?**
In Week 2, a lender BuiltWith knew nothing about was counted as "no gateway". That's a guess. Now "no data" gets its own route, so we don't put a lender we know nothing about into a sequence.

**14. Why is the routing done in code, not AI?**
The code step is a few lines with fixed rules. No AI, no credits, and the same answer every time. It uses the same competitor list as my Week 2 Gateway Status column, so the two builds agree.

## Testing, cost and status

**15. How did you test it?**
On 10 lenders first, checking each result against my Week 2 table. Then I ran the other 14, picked by record ID so no lender was charged twice.

**16. What did you get?**
21 Ready for review (3 in cell C, all on Flutterwave; 18 in cell D), 1 Needs research (secucash.vip) and 2 Drop (Nextpayday and Creditville). That matches Week 2 lender for lender. The only difference is secucash, which is deliberate.

**17. What did it cost?**
23 credits. BuiltWith ran on 24 lenders and one was refunded because it found no data. Loading, code, rules and write-backs were free.

**18. Is it live? Could it run up a bill?**
It's published, so it runs only when a new lender joins the segment, at about 1 credit each. Nothing joins unless I load more lenders. Publishing didn't re-run the 24 already done.

**19. How did you build it?**
From Claude Code, using the Clay CLI and plugin that Sandra showed, then I checked every part in the Clay app. It's visible on the canvas: trigger, BuiltWith, code, rules, and three write-backs.

## Limits and next steps

**20. What would you do next?**
Load next month's FCCPC approvals so they flow through the live workflow. Then send Ready for review lenders on to find people and emails (my Week 2 Contacts step), and into HubSpot in Week 3.

**21. What's weak about it?**
BuiltWith only sees what's on the public website. App-first lenders may use a gateway inside their app that we can't see, which is why cell D is the "weakest" cell and gets a lighter message. Also, the workflow and segment links only open inside my Clay workspace on the free plan, so the Loom is the proof.
