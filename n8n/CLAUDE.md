# n8n workflow builder: Paystack GTM OS

## What this folder is for
Build, test and fix n8n workflows for Paystack's outbound to Nigerian mid-market and enterprise (W1: FCCPC newly approved digital lenders).
Claude writes importable workflow JSON into this folder. I paste it into n8n myself.

## Environment
- n8n: Cloud free trial at valthebuilder.app.n8n.cloud. The editor has a Publish button, not an Active toggle. The public API is blocked on the trial.
- Data comes from: the Clay table "Contacts" (workbook "V1: Paystack · W1 FCCPC Approved Lenders"), an HTTP API column posting one row at a time to an n8n webhook.
- Results go to: a Google Sheet, tab "Leads".
- Context files: ../CLAUDE.md (root map and rules), ../context/icp/icp.md, ../output/campaigns/fccpc-approved-lenders/workflow-spec.md, ../context/crm/crm-design.md.

## Files
- wireframe.md: the brief for clay-to-sheet.json. Read it first.
- clay-to-sheet.json: Week 4 build (Clay row → score check → hot, other or review → Leads tab).
- build-log-text.md: Week 4 Build Log text.
- build-summary.md: Week 4 explained in plain English (Google Doc copy exists).
- paystack-replies.json: Week 4 build-along (reply triage). Practice, not graded.

## Tools
- n8n MCP server (n8n-mcp): search nodes, check settings and validate workflows. Never guess a node name or a parameter.
- n8n Skills (n8n-mcp-skills:*): expression syntax, workflow patterns, validation, node configuration, Code nodes.

## How to build
1. Read wireframe.md. If the trigger, a failure path or "Done means" is missing, ask me before building.
2. Check nodes and settings with the MCP.
3. Write the workflow as importable JSON in this folder.
4. Validate it with the MCP before showing it to me.
5. Explain each node in one line, and list what I must do by hand (credentials, picking the sheet).
6. Check the result against "Done means" in wireframe.md.
7. Log the change in this week's work log, as the root CLAUDE.md rules say.

## Conventions
- Field names from Clay, exactly: first_name, last_name, job_title, company, email, linkedin_url, fit_score.
- Leads tab headers, exactly: first_name, last_name, job_title, company, email, linkedin_url, fit_score, route, reasons.
- Read the webhook fields from the body ($json.body).
- Name nodes for what they do ("Check fields and score", not "Code1").
- Code nodes start their notes with "Why Code:".
- Error path and Runs audit tab: not in scope this week (core build only).

## Rules
- Never put credentials, API keys, sheet IDs or webhook URLs in a file.
- Never publish (activate) a workflow. I do that myself.
- For any AI node, use the exact model I name. If I have not named one, ask.
- Missing data goes to review. Never score or route on a guess.
- Parallel Google Sheets appends overwrite each other (15 rows in 2 s lost 11 on 2026-11-30). Rate-limit the Clay HTTP API column and check the Sheet, not only n8n "success".
- Clay leaves empty cells out of the body: treat a missing key the same as an empty value.
- In the Clay HTTP API body, turn off the "required" toggle on every tag except fit_score, or Clay skips rows with an empty email ("Some inputs missing").
- fit_score must be a number from 0 to 100. Anything else goes to review.
- Confirm, never assume. If a requirement is unclear, ask.
- Google Sheets Sheet field: after import, use "By Name" (Leads) or re-pick the tab from the list. "From list" with the typed name "Leads" fails with "Sheet with ID Leads not found" (learned 2026-11-29).
