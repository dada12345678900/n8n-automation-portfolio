# Competitor Ad Spy

**Type:** AI Workflow

Weekly scrape of competitors' long-running Meta Ad Library ads; AI extracts hooks and angles into a creative brief.

## Nodes
Schedule Trigger, Apify, Filter, OpenAI, Google Sheets, Telegram

## Credentials you need (add in n8n → Credentials)
Apify, OpenAI, Google Sheets, Telegram

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Open the **CONFIG** node (if present) and fill in your IDs (sheet ID, ad account, chat ID).
3. Pick your credentials in each node.
4. Run once with **Execute workflow** on test data, then activate.

> Safe by default: imported inactive; anything that spends money or sends messages needs human approval.
