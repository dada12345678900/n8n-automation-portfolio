# Lead Ads Instant Follow-up

**Type:** Workflow

New Facebook Lead Ad → AI scores the lead → logged to a sheet/CRM → instant follow-up email; hot leads ping the team.

## Nodes
Facebook Lead Ads Trigger, OpenAI, IF, Google Sheets, Gmail, Slack/Telegram

## Credentials you need (add in n8n → Credentials)
Facebook Lead Ads, OpenAI, Google Sheets, Gmail

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Open the **CONFIG** node (if present) and fill in your IDs (sheet ID, ad account, chat ID).
3. Pick your credentials in each node.
4. Run once with **Execute workflow** on test data, then activate.

> Safe by default: imported inactive; anything that spends money or sends messages needs human approval.
