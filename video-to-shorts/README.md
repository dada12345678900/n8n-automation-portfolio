# Long Video → Shorts with Approval

**Type:** Workflow

New long video is sent to a clipping API, clips are approved in Telegram, approved clips get AI titles and captions. Stops before posting.

## Nodes
RSS/Drive Trigger, HTTP Request (clipping API), Telegram send-and-wait, OpenAI, Google Sheets

## Credentials you need (add in n8n → Credentials)
Clipping API, Telegram, OpenAI

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Open the **CONFIG** node (if present) and fill in your IDs (sheet ID, ad account, chat ID).
3. Pick your credentials in each node.
4. Run once with **Execute workflow** on test data, then activate.

> Safe by default: imported inactive; anything that spends money or sends messages needs human approval.
