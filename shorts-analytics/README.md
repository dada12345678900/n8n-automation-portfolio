# Weekly Shorts Analytics

**Type:** Workflow

Every Monday, YouTube Analytics per video (views, watch time, average view %) is appended to a sheet to learn what keeps viewers watching.

## Nodes
Schedule Trigger, Google Sheets, HTTP Request (YouTube Analytics API)

## Credentials you need (add in n8n → Credentials)
YouTube Analytics API, Google Sheets

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Open the **CONFIG** node (if present) and fill in your IDs (sheet ID, ad account, chat ID).
3. Pick your credentials in each node.
4. Run once with **Execute workflow** on test data, then activate.

> Safe by default: imported inactive; anything that spends money or sends messages needs human approval.
