# Weekly AI Client Summary

**Type:** AI Workflow

Every Monday, AI reads the week's ad numbers and emails a plain-English summary: what worked, what to cut, where to scale.

## Nodes
Schedule Trigger, Google Sheets, OpenAI, Gmail

## Credentials you need (add in n8n → Credentials)
Google Sheets, OpenAI, Gmail

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Open the **CONFIG** node (if present) and fill in your IDs (sheet ID, ad account, chat ID).
3. Pick your credentials in each node.
4. Run once with **Execute workflow** on test data, then activate.

> Safe by default: imported inactive; anything that spends money or sends messages needs human approval.
