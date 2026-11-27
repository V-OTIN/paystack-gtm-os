# What we built in Week 1, in plain English (the Paystack Context OS)

Built 7 to 12 Nov 2026 for the Week 1 brief (Bolaji's class): a Context OS for one company, put on GitHub, with research, an ICP, a signal matrix, a system map and one fully specced workflow. Built in Claude Code inside VS Code, using the skills from Bolaji's GTM Starter Kit. Company: Paystack. Repo: https://github.com/V-OTIN/paystack-gtm-os (public).

## The idea, like you're 5

Imagine you're starting a new job selling for Paystack. Before you send a single email, you need to know: what does Paystack sell, who should we sell to, how do we spot the right moment to reach them, and what do we say?

Most people keep that in their heads or in scattered docs. A **Context OS** is one tidy folder that holds all of it, so that **Claude can read it too**. Every time Claude helps (finding leads, writing emails, building in Clay or HubSpot), it reads the folder first, so its work is based on real facts about Paystack, not guesses.

Think of it as the **brain** of the outbound system. Weeks 2 and 3 are the hands (Clay finds and checks the lenders, HubSpot tracks them), but they all follow what the brain says.

Three rules keep the brain honest:

- **Every company fact has a source**, a link showing where it came from.
- **Never invent numbers.** If we don't know, we write "Not found".
- **Guesses are labelled INFERRED**, so nobody mistakes a guess for a fact.

## What's where in the folder

| Folder | What's in it, in plain words |
|---|---|
| CLAUDE.md | The front page. Tells Claude who Paystack is, where everything lives and the rules. Claude reads it every session |
| context/docs/research/ | The raw facts about Paystack, each with a link: company, customers, competitors, market, signals, voice |
| context/icp/ | Who we sell to (ICP), the people we talk to (personas) and the signal matrix |
| context/positioning/, context/messaging/, context/brand-kit/ | What we say and how we say it: value proposition, positioning, competitors, message pillars, tone of voice, approved facts |
| context/docs/gtm-system.md | The map of the whole outbound machine, step by step |
| output/campaigns/ | 18 campaign ideas, and the full spec and copy for the one we chose (W1) |
| knowledge-base/ | Bolaji's playbooks: how to build a signal matrix, write copy, use Clay |
| weekly-priorities/, work-log/ | This week's to-do list, and a diary of every change |

## Step by step

1. **Made the folder (the scaffold).** Created the empty structure above, the CLAUDE.md front page, a README and the first weekly priorities and work log.
2. **Put it on GitHub.** GitHub is like Google Drive for code and docs, but it keeps every version. The repo is public, so faculty can open it: https://github.com/V-OTIN/paystack-gtm-os
3. **Plugged in the tools.** Copied Bolaji's GTM Starter Kit (skills like /signal-matrix, /campaign-strategy, /build-workflow-spec and /campaign-copy, plus the playbooks). Connected Miro for diagrams and Notion for publishing.
4. **Researched Paystack, with sources.** Six research files: what Paystack sells and charges, who its customers are (including about 60 Wall of Love quotes), its competitors, the rules in each market, buying signals, and how Paystack talks about itself, word for word. paystack.com blocked automated reading, so some pages were copied in by hand. Where sources disagreed (for example 200,000 vs 300,000 businesses), we wrote down the conflict instead of picking one.
5. **Wrote the ICP and the personas, then challenged them.**
   - **ICP** (Ideal Customer Profile) is the description of the perfect company to sell to, in five layers: what the company is, what tech it uses, what's happening to it right now, who the buyer is, and whether it's ready.
   - **Personas** are the three people we talk to: the **champion** (the technical lead, such as a CTO, who would build with Paystack), the **economic buyer** (the CEO or finance lead, who signs) and the **influencer** (the product or operations lead).
   - Then we argued with it like a tough Head of Sales would. That added hard rules, such as never targeting existing Paystack customers (they're proof, not targets) and ranking industries by evidence.
   - **The ICP in one sentence:** Nigerian mid-market and enterprise businesses that take payments digitally, in the industries the research backs best (fintech and betting first), and that aren't on Paystack yet.
6. **Built the signal matrix.** A signal is a clue that a company might need Paystack *right now*, like a new licence, a new job opening or new funding.
   - **Matrix 1:** 5 segments (fintech, betting, education, corporates and government, mobility) x 3 personas, with what to say to each.
   - **Matrix 2:** 15 signals, each scored on four tests; 12 kept, 3 thrown out.
   - **Top 5 to build:** FCCPC newly approved lenders, expansion hiring in Ghana, Kenya, South Africa and Côte d'Ivoire, payments hiring that names a competitor, newly licensed betting operators, and new funding plus a competitor's gateway.
7. **Mapped the whole system.** gtm-system.md describes the outbound machine in 12 steps, from the Context OS through signals, finding companies, checking fit, finding people and emails, sending, handling replies and the CRM, to a weekly feedback loop. Every step names its tool and every decision. We then drew it as a flowchart on a Miro board (38 boxes, 3 rows).
8. **Specced one workflow: W1, FCCPC newly approved lenders.** In Nigeria, digital lenders must be approved by the FCCPC (the consumer protection regulator), which publishes a list. A lender appearing on that list is a perfect moment: it's now official and about to grow, and lenders move money both ways (repayments in, loans out), which is exactly what Paystack does.
   - **Who's in:** lenders on the FCCPC list. **Who's out:** existing Paystack customers, competitors, and lenders with no website.
   - **The 4 cells.** Each lender is sorted by two questions: is it newly approved or already on the list, and does its website show a competitor's gateway or no gateway at all? That gives 4 boxes (A, B, C, D), and each box gets its own message.
   - **The variables** (11 of them) are the blanks the emails fill in, each tied to where the data comes from.
9. **Wrote and approved the copy.** First we wrote the approved facts (facts.md): what we're allowed to claim, the only customer name we may use as proof (Renmoney), and banned words. Then 3 emails and 2 LinkedIn messages, each checked through the eyes of a CTO at a Nigerian lender and fixed line by line.
10. **Wrote what we say and how.** Value proposition, positioning, competitors (12 of them, with where Paystack wins and loses), core message with four pillars, tone of voice, and all the customer stories in one place.
11. **Brainstormed 18 campaign ideas** with /campaign-strategy, ranked by how strong the signal is and how easy the data is to get. W1 ranked top, which is why we built it.
12. **Published and submitted.** Published the Context OS to Notion as a readable copy (GitHub stays the source of truth), and filled in the Build Log.

## What came out

| Deliverable | Where |
|---|---|
| Context OS on GitHub | https://github.com/V-OTIN/paystack-gtm-os |
| Research (6 files, every fact sourced) | context/docs/research/ |
| ICP, personas, signal matrix | context/icp/ |
| GTM system map and Miro flowchart | context/docs/gtm-system.md; https://miro.com/app/board/uXjVEOwCk1Y=/ |
| W1 workflow spec with approved copy | output/campaigns/fccpc-approved-lenders/workflow-spec.md |
| 18 campaign ideas | output/campaigns/campaign-strategy.md |

## How Week 1 feeds the later weeks

- **Week 2 (Clay):** took the W1 spec and built it. Clay loaded the FCCPC list, found websites, checked each site's payment gateway and sorted the lenders into the 4 cells.
- **Week 2B (Clay Audiences):** turned that test table into something that runs by itself every month.
- **Week 3 (HubSpot):** took the fit result and added the CRM: a good-fit lender who replies "interested" becomes an MQL, then a deal.

None of that would be consistent without the Week 1 brain. Every later step points back to these files.

## Lessons

- **Context first, tools second.** Clay and HubSpot are only as good as the rules you give them, and the rules live in the Context OS.
- **Sources or it didn't happen.** Facts with links, gaps marked "Not found", guesses marked INFERRED.
- **Challenge your own ICP.** The Head of Sales pass caught real mistakes, such as targeting existing customers.
- **Pick one workflow and go deep.** One fully specced play (W1) beat five half-built ones.

## Links

- Repo: https://github.com/V-OTIN/paystack-gtm-os
- Miro board: https://miro.com/app/board/uXjVEOwCk1Y=/
- Notion copy: https://app.notion.com/p/416ca87d1d13813a9634f2ab607eb29c
