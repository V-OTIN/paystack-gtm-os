# Week 3 HubSpot build guide: Paystack W1 lenders, Interested reply → MQL → deal

**What you'll have at the end:** the Paystack Lenders (W1) pipeline, 8 custom properties, a Needs review segment, Workflow 1 (Interested reply → MQL, with owner, task and notification), Workflow 2 (SQL → deal), and 4 test records that prove it. The design and the reasons are in [crm-design.md](../../../../context/crm/crm-design.md). This follows the class build-along (PaidHR), changed for Paystack's outbound motion.

**Time:** about 75 minutes. **Cost:** nothing beyond the HubSpot trial. Clay is not used this week (the trial is off); the ICP data comes from the Week 2B results in [test-records.csv](test-records.csv) (a copy is in Downloads: `paystack-w1-hubspot-test-records.csv`).

**Passing bar (from the brief):** a buyer-led pipeline; a record that meets the rule you wrote; a lifecycle stage moved by a workflow (one record that qualifies, one that doesn't); an owner, task and due date. Take a screenshot at every 📸.

**Three rules:** create a property before anything writes to it; test on one record before trusting it; leave re-enrolment off.

---

## Part 0. Check the trial (2 min)

1. Log in to HubSpot (the account you made for the bootcamp, not an employer's).
2. In the left menu, under **Sales**, look at **Sales Workspace**. If it has a lock icon, the trial is not on yet: click **Sales Workspace** → **Start 14-day trial** (not Talk to Sales) → **Get started**. No card is needed. Workflows need this trial.
3. Write down the trial end date (14 days from the start). It must still be on for Week 4.

## Part 1. Currency to naira (2 min)

Do this before creating any deal, because HubSpot may lock it afterwards.

1. Click the **gear icon** (Settings) in the top bar.
2. Left menu: **Account Management** → **Account Defaults** → the **Currency** tab.
3. Set the company currency to **NGN (Nigerian naira)**. Save.

## Part 2. Create the 8 properties (15 min)

Clay and workflows can only write to properties that already exist, and the dropdown options must match the CSV text letter for letter, or the import leaves them blank.

1. Gear icon → left menu **Data Management** → **Properties** (some accounts show just **Properties**).
2. At the top, the **Select an object** dropdown says **Contact properties**. Click **Create property** (top right).
3. A panel opens. Fill in **Label**, leave **Group** as Contact information, click **Next**, pick the **Field type**, add the options if it's a dropdown (click **Add an option** for each, type the label; HubSpot fills the internal value for you), then **Create**.

**Contact properties** (object dropdown = Contact properties):

| Label | Field type | Options, typed exactly |
|---|---|---|
| ICP fit | Dropdown select | `Meets criteria` · `Doesn't meet criteria` · `Needs review` |
| ICP reason | Single-line text | (none) |
| Reply class | Dropdown select | `Interested` · `Referral` · `Not now` · `Already a customer` · `Using a competitor` · `Not a fit` · `Unsubscribe` · `Out of office` · `Objection` |
| W1 Persona | Dropdown select | `Champion` · `Economic buyer` |

4. Change the **Select an object** dropdown to **Company properties**, then create:

| Label | Field type | Options, typed exactly |
|---|---|---|
| FCCPC S/N | Number (format: unformatted number) | (none) |
| W1 Route | Dropdown select | `Ready for review` · `Needs research` · `Drop: already on Paystack` |
| W1 Gateway status | Dropdown select | `competitor` · `none_detected` · `paystack` · `no_data` |
| W1 Cell | Dropdown select | `A` · `B` · `C` · `D` |

Check: the apostrophe in "Doesn't meet criteria" must be a straight one (`'`), same as the CSV.

📸 Contact properties list searched for "ICP" or "W1" and "Reply class"; Company properties searched for "W1".

## Part 3. Create the pipeline (8 min)

1. Gear icon → left menu **Data Management** → **Objects** → **Deals** → the **Pipelines** tab.
2. Click **Create pipeline**, name it **Paystack Lenders (W1)**, click **Create**.
3. HubSpot adds default stages. Rename, add (**+ Add stage**) and delete them until you have exactly these, in this order, with these win % (the **Deal probability** column):

| Stage | Win % | Move a deal here when the buyer... |
|---|---|---|
| Discovery held | 20 | talked through how they collect repayments and send loans today |
| Technical evaluation | 40 | had their tech team open a test account or review the API docs |
| Commercials | 60 | is reviewing a pricing proposal |
| Compliance and activation | 80 | submitted business documents for a live account |
| Closed won | 100 | is live and processed a first live transaction |
| Closed lost | 0 | said no, chose another provider, or went quiet under the policy |

4. Click **Save**.
5. Optional, 2 min: on the same page click **Edit stage properties** (or the stage's settings) → make **Amount** required at **Commercials** and **Closed lost reason** required at **Closed lost**. Save.

📸 The pipeline page showing all 6 stages with win %.

## Part 4. Check the lifecycle stages (1 min)

1. Gear icon → **Data Management** → **Objects** → **Contacts** → **Lifecycle stage** tab.
2. Leave HubSpot's defaults (Subscriber, Lead, MQL, SQL, Opportunity, Customer, Evangelist, Other). Nothing to change. The rules for each stage are in crm-design.md section 2.

## Part 5. Import the 4 test records (10 min)

The 4 contacts are made-up test people (example.com emails, nobody gets emailed) at real W1 lenders. Company facts come from the Week 2B Clay results.

**First, stop HubSpot making a fake "example.com" company:**
1. Gear icon → **Data Management** → **Objects** → **Companies**.
2. Find **Automatically create and associate companies with contacts** and turn it **off** for now. (Turn it back on after the import if you want.)

**Now import:**
1. Top menu **CRM** → **Contacts** → **Import** (top right) → **Start an import**.
2. Choose **File from computer** → **Next**.
3. Choose **One file** → **Next**.
4. Choose **Multiple objects** → **Next**.
5. Tick **Contacts** and **Companies** → **Next**.
6. Upload `paystack-w1-hubspot-test-records.csv` from Downloads. Leave **Create and update** selected. **Next**.
7. Map the columns. For each row of the file, set the **Import as** object and the **HubSpot property**:

| CSV column | Import as | HubSpot property |
|---|---|---|
| First Name | Contact | First name |
| Last Name | Contact | Last name |
| Email | Contact | Email |
| Job Title | Contact | Job title |
| Lifecycle Stage | Contact | Lifecycle stage |
| W1 Persona | Contact | W1 Persona |
| ICP fit | Contact | ICP fit |
| ICP reason | Contact | ICP reason |
| Contact Company Name | Contact | Company name |
| Company name | Company | Company name |
| Company Domain Name | Company | Company domain name |
| FCCPC S/N | Company | FCCPC S/N |
| W1 Route | Company | W1 Route |
| W1 Gateway status | Company | W1 Gateway status |
| W1 Cell | Company | W1 Cell |

8. **Next** → name the import `Paystack W1 test records` → tick the consent box → **Finish import**.
9. When it finishes, open **CRM → Contacts**. You should see 4 contacts named Test, each with a company. Open **Test Letshego CTO** and check: ICP fit = Meets criteria, Lifecycle stage = Lead, and the Letshego company on the right with W1 Route = Ready for review. Open **Test Branch Country Manager**: Lifecycle stage = Customer.

If a value is blank, the dropdown option text doesn't match the CSV. Fix the option in Part 2 and set the value by hand on that record.

## Part 6. Needs review segment (3 min)

1. **CRM** → **Segments** (older menus: **Lists**) → **Create segment**.
2. Object: **Contacts**. Type: **Active** (updates on its own). **Next**.
3. Name: **W1 · Needs review**.
4. **+ Add filter** → search **ICP fit** → **is any of** → **Needs review** → apply.
5. **Save**. It should show 1 contact (Test Secucash CTO).

## Part 7. Workflow 1: Interested reply → MQL (15 min)

This is the handoff: the stage moves because the rule says so, someone owns the lead, and the next step has a due date.

1. Top menu **Automation** → **Workflows** → **Create workflow** → **From scratch**.
2. Choose **Contact-based** → **Next** (or **Blank workflow**, then pick Contact).
3. Click the name at the top-left and rename it **Paystack W1 · Interested reply → MQL**.

**Trigger**
4. Click **Set up triggers** → **When filter criteria is met**.
5. **Contact properties** → **Reply class** → **is any of** → **Interested** → **Apply filter**.
6. Click **+ Add filter** (AND, same group) → **Lifecycle stage** → **is any of** → **Lead** → **Apply filter**. This keeps customers and later stages out.
7. Click **Save** on the trigger panel.

**Branch on ICP fit**
8. Click the **+** under the trigger → **Branch** → **Based on one property value** (may be called "Split by property value").
9. Property: **ICP fit**. Add branches for **Meets criteria**, **Doesn't meet criteria**, **Needs review**. HubSpot adds a **None met** branch automatically. **Save**.

**Meets criteria branch** (click the + under it each time):
10. **Set property value** (under CRM / Edit record) → **Lifecycle stage** → **Marketing qualified lead** → **Save**.
11. **Rotate record to owner** → pick yourself → leave **Overwrite current owner** off → **Save**.
12. **Create task** → Type **Email** → Title: `Reply to ` then insert the token **First name** (click the token/personalize icon) then ` and offer a discovery call` → Due: **1 business day** after the task is created → Priority **High** → Assign to **Contact owner** → **Save**.
13. **Send internal email notification** (or **Send in-app notification**) → Recipients: **Contact owner** → Subject: `New MQL: [First name], [Company name]` (insert both as tokens) → Body: `Why: ` then the token **ICP reason**, plus the record link HubSpot offers → **Save**.

**Doesn't meet criteria branch:**
14. **Set property value** → **Lead status** → **Unqualified** → **Save**. Lifecycle stays Lead; ICP reason is already on the record.

**Needs review branch:** leave empty. The W1 · Needs review segment catches it and a person decides.

**None met branch** (ICP fit blank, Clay never wrote it):
15. **Set property value** → **ICP fit** → **Needs review** → **Save**. Now it lands in the review segment instead of being guessed.

**Turn it on**
16. Click **Review and publish** (top right). Check **Re-enrollment** is **off**.
17. When HubSpot asks about contacts that already meet the trigger, choose **No, only enroll contacts who meet the criteria from now on** (none have a Reply class yet, so it makes no difference).
18. Click **Turn on**.

📸 The whole workflow canvas showing the trigger and all branches.

## Part 8. Test Workflow 1 (10 min)

You are acting as the SDR who just read an Interested reply.

1. **CRM → Contacts** → open **Test Letshego CTO** → in the left panel find **Reply class** (use the search box under About this contact) → set it to **Interested**. It saves on its own.
2. Do the same on **Test Creditville CTO**, **Test Secucash CTO** and **Test Branch Country Manager**.
3. Wait 1 to 2 minutes, then refresh each record. What you should see:

| Record | Expected |
|---|---|
| Test Letshego CTO | Lifecycle stage = **Marketing Qualified Lead**, Contact owner = you, a task "Reply to Test and offer a discovery call" due next business day (Tasks card on the right), a notification in your inbox or bell |
| Test Creditville CTO | Lifecycle stage still **Lead**, Lead status = **Unqualified**, ICP reason "Paystack already on the lender's site" |
| Test Secucash CTO | Lifecycle stage still **Lead**, ICP fit **Needs review**, listed in the W1 · Needs review segment |
| Test Branch Country Manager | **Not enrolled**. Lifecycle stage still **Customer** |

4. Proof that the workflow moved it: on Test Letshego CTO, open the **Activity** tab, or the Lifecycle stage property → **Details / View history**. It shows "Updated by workflow Paystack W1 · Interested reply → MQL". You can also open the workflow → **Enrollment history**: Letshego, Creditville and Secucash enrolled; Branch not.

📸 Letshego record (stage, owner, task, workflow in history); Creditville record (Lead, Unqualified, reason); Secucash in the segment; Branch record (Customer); the workflow's Enrollment history.

If nothing happens: check the workflow is **On**, and that Reply class says Interested (not blank). If Letshego went to None met, its ICP fit was blank: the import didn't match the dropdown text.

## Part 9. Workflow 2: SQL → deal (10 min)

Recommended: it joins the lifecycle to the pipeline and shows the deal stage in use.

1. **Automation → Workflows → Create workflow → From scratch → Contact-based**. Name it **Paystack W1 · SQL → deal**.
2. Trigger: **When filter criteria is met** → **Lifecycle stage** → **is any of** → **Sales qualified lead** → **Save**.
3. **+** → **Create record** → **Deal**:
   - Deal name: insert the token **Company name**, then type ` · Paystack W1`
   - Pipeline: **Paystack Lenders (W1)**. Deal stage: **Discovery held**
   - Amount: leave **blank** (Paystack prices per transaction; sales enters it from the buyer's own volume at Commercials)
   - Deal owner: **Contact owner**
   - Associations: tick the enrolled **contact** and its **associated company**
   - **Save**
4. **+** → **Create task** → Type **To-do** → Title `Confirm monthly volume and set the Amount` → Due **2 business days** → Assign to **Contact owner** → **Save**.
5. **+** → **Set property value** → **Lifecycle stage** → **Opportunity** → **Save**.
6. **Review and publish** → Re-enrollment **off** → **Turn on**.

**Test it:**
7. Open **Test Letshego CTO** → set **Lifecycle stage** to **Sales qualified lead** by hand (this is sales after a good discovery call).
8. Wait 1 to 2 minutes, refresh. Expected: Lifecycle stage = **Opportunity**; on the right, a deal **Letshego · Paystack W1** at **Discovery held**, owned by you, linked to the contact and the Letshego company; a task to confirm the amount.
9. **CRM → Deals** → switch the pipeline dropdown to **Paystack Lenders (W1)** (board view): the deal sits in Discovery held.

📸 Workflow 2 canvas; the Letshego record at Opportunity with the deal; the pipeline board.

## Part 10. Optional: one report (5 min)

**Reporting → Reports → Create report → Custom report builder** → data source **Contacts** → filter **Email contains example.com** → group by **Lifecycle stage** → chart: bar → **Save** to a new dashboard **Paystack · Week 3**. Add a second report: **Deals** in pipeline Paystack Lenders (W1), grouped by **Deal stage**.

## Part 11. Optional: invite faculty view-only (2 min)

Gear icon → **Users & Teams** → **Add users** → **Create new** → their email from the Set Up HubSpot guide → Seat **View-Only** → **Add users**. Then they can open your build directly.

---

## Screenshot checklist for the Build Log

1. Properties (contact and company)
2. Pipeline with 6 stages and win %
3. Workflow 1 canvas
4. Letshego record: MQL, owner, task due, workflow in history
5. Creditville record: Lead, Unqualified, reason
6. Secucash in W1 · Needs review
7. Branch record still Customer, not enrolled
8. Workflow 1 enrollment history
9. Workflow 2 canvas, Letshego at Opportunity with the deal, the pipeline board

Upload them to a Google Drive folder ("Week 3 HubSpot Screenshots: Paystack W1"), set to Anyone with the link can view, and put the folder link in the Build Log. The Build Log text is in [build-log-text.md](build-log-text.md).
