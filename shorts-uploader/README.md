# Shorts Uploader + Cloud Backup

**Type:** Workflow

Scheduled YouTube Shorts upload (checks ≤60s and vertical), backup to Dropbox, verifies both, then deletes the local file to save storage.

## Nodes
Schedule Trigger, Code, YouTube, Dropbox, Google Sheets

## Credentials you need (add in n8n → Credentials)
YouTube (Data API v3), Dropbox, Google Sheets

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Open the **CONFIG** node (if present) and fill in your IDs (sheet ID, ad account, chat ID).
3. Pick your credentials in each node.
4. Run once with **Execute workflow** on test data, then activate.

> Safe by default: imported inactive; anything that spends money or sends messages needs human approval.
