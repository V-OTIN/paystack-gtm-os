# What we built in n8n for Week 4, in plain English (W1 FCCPC approved lenders)

Built 28 to 30 Nov 2026 for the Week 4 brief: connect the Week 2 Clay table to n8n, score and route every row by a written rule, and log the result in a Google Sheet. Built in n8n Cloud (free trial), Clay and Google Sheets, with Claude Code writing and checking the workflow. Rule and card: [wireframe.md](wireframe.md). Workflow: [clay-to-sheet.json](clay-to-sheet.json).

## The idea, like you're 5

- In Week 2, Clay was the **detective**. It found the lenders and the right people at each one.
- In Week 3, HubSpot was the **notebook with rules**.
- In Week 4, n8n is the **post office**. Every time Clay finishes a person, it posts a letter to n8n. n8n opens the letter, checks nothing important is missing, reads the score, and drops the letter into one of three trays: **hot**, **other** or **review**. Then it writes the letter into a Google Sheet so a person can see every tray.

Three words make this work:

1. **Webhook**: n8n's letterbox. It is a web address that waits for letters (here, `.../webhook/clay-leads`).
2. **Node**: one step in the workflow, like one person on the post office line.
3. **Publish**: switches the workflow on, so the letterbox is open all the time (this n8n version says Publish, not Active).

## The rule (written before building anything)

- A person with a **fit_score of 70 or higher** is **hot**.
- **Below 70** is **other**.
- If **fit_score, email or company is missing**, or the score is not a number from 0 to 100, the person goes to **review**, with the reason written down (for example "Missing: email"). The robot never guesses a score.

**fit_score** is a free Clay formula built from the gates we made in Week 2:

| Clay says | fit_score |
|---|---|
| Send Ready? is true (right person, email found, email matches the lender's domain) | 85 |
| Ready to Contact? is true, but not send-ready | 60 |
| Anything else | 30 |

These values were chosen for the bootcamp build. They are not measured.

## What's where

| Thing | Name | Where to find it |
|---|---|---|
| The workflow | **Paystack W1: Clay to Sheet** (published) | n8n → Overview |
| The letterbox | webhook path `clay-leads` | first node, "Clay row in" |
| The score column | **fit_score** (formula) | Clay → V1: Paystack · W1 FCCPC Approved Lenders → Contacts |
| The sender | **HTTP API** column | same Clay table, last column |
| The results | **Paystack W1 Leads** → tab **Leads** | Google Sheets |
| The rules for Claude | [n8n/CLAUDE.md](CLAUDE.md) | this repo |
| Practice workflow | **Paystack replies: classify and route** | n8n → Overview, and [paystack-replies.json](paystack-replies.json) |

## The workflow, node by node

1. **Clay row in** (Webhook): receives one Clay row as a POST.
2. **Check fields and score** (Code): checks fit_score, email and company are there, reads fit_score as a number, and writes **route** and **reasons**.
3. **Route** (Switch): sends the row down one of three roads.
4. **Hot**, **Other**, **Review**: one end point per road, so the three branches are easy to see on the canvas.
5. **Append to Leads tab** (Google Sheets): adds the row to the Sheet with all 9 columns: first_name, last_name, job_title, company, email, linkedin_url, fit_score, route, reasons.

## Step by step

1. **Practice first (the class build-along).** Claude Code wrote a reply-sorting workflow from the class prompt, renamed from PaidHR to Paystack: a reply comes in, keyword rules sort it into interested, unsubscribe or review, and each goes to its own Sheet tab, with Slack messages for interested and review replies and a HubSpot contact for interested ones. We imported it, connected the Sheet, Slack and HubSpot, and published it. It is practice, not graded.
2. **Set up Claude Code for n8n.** We installed the n8n MCP server (so Claude can look up real node settings and check a workflow before we import it), the n8n Skills, and n8n's own MCP for the workspace. We filled in [n8n/CLAUDE.md](CLAUDE.md) from the class starter: the setup, the field names, and the rules (never put keys or URLs in a file, missing data goes to review, never publish for me).
3. **Wireframed it.** We filled in the wireframe card ([wireframe.md](wireframe.md)): trigger, input, steps, branches, output, what happens if it fails, and what "done" means.
4. **Made the Sheet.** "Paystack W1 Leads", tab Leads, with the 9 headers in row 1.
5. **Claude Code wrote the workflow.** It checked the logic on 9 test cases (85, 40, no email, "85" as text, exactly 70, "abc", no score, 150, blank company) and validated the file with the n8n MCP: 0 errors.
6. **Imported and published it in n8n**, and connected the Google Sheets node.
7. **Tested with 4 fake rows.** The routing was right first time, but all 4 runs failed at the last step: "Sheet with ID Leads not found". The Sheet field was set to "From list" but still held the typed word "Leads", so n8n looked for a tab whose hidden ID was "Leads". We switched it to "By Name", republished, and all 4 runs passed.
8. **Added fit_score in Clay.** The first try showed "Invalid formula": the column names were typed as text instead of being inserted as tags with `/`. The gate columns are text ("true" or "false"), so the formula compares them to the word "true".
9. **Added the HTTP API column in Clay.** It POSTs each row to the n8n letterbox with a Content-Type: application/json header and a body that maps 7 Clay columns to the 7 field names. Auto-run is off, and it only runs when fit_score has a value.
10. **Tested 1 real row**, then 5 more chosen to hit every road.
11. **Ran the other 15 rows**, using "Run 15 empty or out-of-date rows" so nothing was sent twice.
12. **Updated the Context OS**: an "Automation layer: n8n" section in [gtm-system.md](../context/docs/gtm-system.md), committed and pushed to GitHub.

## The result

| Test | What should happen | What happened |
|---|---|---|
| Fake row, score 85 | hot | hot ✅ |
| Fake row, score 40 | other | other ✅ |
| Fake row, no email | review, "Missing: email" | review, "Missing: email" ✅ |
| Fake row, score "85" as text | hot | hot ✅ |
| First real Clay row (score 85, email found) | hot, row in the Sheet | Clay status 200, n8n success, hot ✅ |
| Real rows with score 60 and an email | other | other ✅ |
| Real rows with no email | review | review, "Missing: email" ✅ |
| All 21 Clay rows | 21 rows in the Sheet | 21 of 21 n8n runs succeeded, but only 10 rows landed at first: 15 rows arrived within two seconds and the parallel Sheets appends overwrote each other. The 11 missing rows were re-sent one at a time on 2 Dec ✅ |

## Funnel

21 W1 contacts in Clay → 21 sent to n8n → 21 runs succeeded → about 8 hot, 2 other and 11 review, going by the Clay values (11 of the 21 have no email, so they go to review).

## Cost

Nothing. n8n is on the free trial (29 of 1,000 executions used), the fit_score formula is free, and the HTTP API column used no paid Clay data credits.

## Not done this week

- **Error alert and a Runs audit tab** (Stretch). Not needed to pass.
- **Hot rows to a sequencer or HubSpot.** The sequencer is still a pending decision.
- **The AI version of the reply sorter** (class Step 5). It needed the class Claude key.
- **De-duplication.** A row sent twice is added twice, so in Clay we only run rows that haven't run yet.

## Lessons

- **Write the rule before you build.** The wireframe card's "If it fails" and "Done means" rows became the test list.
- **Missing data goes to review, never to a guess.** 11 of 21 contacts have no email, and every one of them is in review with the reason.
- **Clay skips a row when a required input is empty** ("Some inputs missing"). We turned off "required" on every tag except fit_score, so those rows still reach n8n and land in review.
- **Clay's body check rejects a column tag with no quotes**, so fit_score is sent as text ("85") and n8n turns it back into a number.
- **In n8n's Sheets node, use "By Name"** for the tab, or pick the tab again from the list after importing.
- **"Success" in n8n is not proof the row landed.** Check the Sheet itself. Parallel Google Sheets appends can overwrite each other, so send Clay rows with a rate limit.
- **Read the Executions tab first.** It showed exactly which node failed and why, every time.
- **Keys and URLs stay out of the repo.** They live in n8n Credentials, the n8n nodes and the Clay column.

## Links

- Workflow JSON: [clay-to-sheet.json](clay-to-sheet.json) (on GitHub: https://github.com/V-OTIN/paystack-gtm-os/blob/main/n8n/clay-to-sheet.json)
- Wireframe card: [wireframe.md](wireframe.md)
- Build rules: [CLAUDE.md](CLAUDE.md)
- Context OS update: [gtm-system.md](../context/docs/gtm-system.md)
- Build Log text: [build-log-text.md](build-log-text.md)
- Practice workflow: [paystack-replies.json](paystack-replies.json)
