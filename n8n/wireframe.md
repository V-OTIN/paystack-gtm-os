# Wireframe card: Clay to Sheet (Paystack W1 leads)

Routing rule: a row with a fit_score of 70 or higher is hot, below 70 is other, and a row with a missing or unreadable fit_score, email or company goes to review.

| Field | Answer |
|---|---|
| Trigger | A Clay row: the HTTP API column in the W1 Contacts table POSTs one row to the n8n webhook (path clay-leads) |
| Input | first_name, last_name, job_title, company, email, linkedin_url, fit_score (a number from 0 to 100) |
| Steps | 1. Receive the row. 2. Check fit_score, email and company are present. 3. Check fit_score is a number from 0 to 100. 4. Set route and reasons. 5. Append the row to the Leads tab |
| Branches | Missing fit_score, email or company → review. fit_score not a number from 0 to 100 → review. 70 or higher → hot. Below 70 → other |
| Output | Every row is one new row on the Leads tab, with route and reasons. Each route ends in its own node on the canvas |
| If it fails | Empty or missing field (Clay drops empty cells from the body): review, never a guessed score, reason says which field. Score sent as text ("85"): read as a number; not a number: review. Sheets down: the run fails and shows in Executions, and Clay can re-run the row. Runs twice: a second row is appended (no de-duplication this week) |
| Done means | 1. fit_score 85 → hot. 2. fit_score 40 → other. 3. No email → review, reason "Missing: email". 4. fit_score "85" as text → hot. 5. 5 real Clay rows land in the Leads tab with at least one hot, one other and one review |

## Fit score in Clay (formula column, no credits)
Send Ready? true → 85. Ready to Contact? true but not send-ready → 60. Otherwise → 30.
Values chosen for the bootcamp build (approved 2026-11-29), not measured.
