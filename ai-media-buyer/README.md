# AI Media Buyer Agent

**Type:** AI Agent

Chat with your Meta ad account in Telegram. The agent pulls insights, flags fatigued ads (frequency > 3 and CTR down 20%+ over 3 days) and winners (ROAS above target), and proposes budget changes. Nothing changes in Ads Manager until a human taps Approve.

## Nodes
Telegram Trigger, AI Agent + memory, HTTP Request (Meta Graph API), Code, Google Sheets, Telegram approval buttons

## Credentials you need (add in n8n → Credentials)
Telegram bot, Meta access token (ads_read), Google Sheets, OpenAI or Anthropic

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Open the **CONFIG** node (if present) and fill in your IDs (sheet ID, ad account, chat ID).
3. Pick your credentials in each node.
4. Run once with **Execute workflow** on test data, then activate.

> Safe by default: imported inactive; anything that spends money or sends messages needs human approval.
