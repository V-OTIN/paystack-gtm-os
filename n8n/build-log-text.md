# Week 4 Build Log text (paste into the Build Log, Week 4 row)

**Week 4: n8n automation (Clay → n8n → Google Sheet)**

- Workflow JSON: https://github.com/V-OTIN/paystack-gtm-os/blob/main/n8n/clay-to-sheet.json
- Wireframe card and routing rule: https://github.com/V-OTIN/paystack-gtm-os/blob/main/n8n/wireframe.md
- n8n build rules (CLAUDE.md): https://github.com/V-OTIN/paystack-gtm-os/blob/main/n8n/CLAUDE.md
- Context OS update (automation layer and stack connection): https://github.com/V-OTIN/paystack-gtm-os/blob/main/context/docs/gtm-system.md

What it does: each row of my W1 Contacts table in Clay (FCCPC newly approved lenders) posts to an n8n webhook through an HTTP API column. n8n checks the fields, reads fit_score and routes the row: 70 or higher is hot, below 70 is other, and a missing or unreadable fit_score, email or company goes to review with the reason. Every row lands in the Leads tab of a Google Sheet with its route and reasons.

fit_score: a free Clay formula from my send gates (Send Ready? = 85, Ready to Contact? = 60, otherwise 30).

Tested: 4 fake rows (85 hot, 40 other, no email review, "85" as text hot), then all 21 Contacts rows from Clay. All 21 n8n runs succeeded, with rows in hot, other and review.

Lessons: Clay skips a row when a required body tag is empty, so only fit_score is required and n8n sends missing emails to review. In the Sheets node, "From list" with a typed tab name fails; use "By Name". Both are now rules in n8n/CLAUDE.md.

The workflow is published (active) in n8n. No credentials, sheet IDs or webhook URLs are in any file.
