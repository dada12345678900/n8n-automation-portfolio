# Shopify Abandoned Cart + Order Alerts

**Type:** Workflow

Checkout started but unpaid after a wait → recovery email. New and high-value orders alert the team and log to Sheets.

## Nodes
Shopify Trigger, Wait, Shopify, IF, Gmail, Google Sheets

## Credentials you need (add in n8n → Credentials)
Shopify, Gmail, Google Sheets

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Open the **CONFIG** node (if present) and fill in your IDs (sheet ID, ad account, chat ID).
3. Pick your credentials in each node.
4. Run once with **Execute workflow** on test data, then activate.

> Safe by default: imported inactive; anything that spends money or sends messages needs human approval.
