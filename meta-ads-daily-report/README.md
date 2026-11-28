# Meta Ads Daily Report

**Type:** Workflow

Every morning, campaign and ad metrics (spend, ROAS, CPA, CTR, hook rate) are pulled from Meta and written to Google Sheets.

## Nodes
Schedule Trigger, HTTP Request (Meta Graph API), Code, Google Sheets

## Credentials you need (add in n8n → Credentials)
Meta access token (ads_read), Google Sheets

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Open the **CONFIG** node (if present) and fill in your IDs (sheet ID, ad account, chat ID).
3. Pick your credentials in each node.
4. Run once with **Execute workflow** on test data, then activate.

> Safe by default: imported inactive; anything that spends money or sends messages needs human approval.
