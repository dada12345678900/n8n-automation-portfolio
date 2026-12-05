# Drive → Facebook Reels Auto-Poster

**Type:** Workflow (36 nodes)

Drop a finished vertical video into a Google Drive "To Post" folder and it posts itself as a Facebook Reel at the next scheduled slot. A same-name `.txt` file becomes the caption, and an optional `.comment.txt` becomes the first comment. Posted files move to "Posted", failures move to "Failed", and every result is reported in Telegram, with a daily summary at 21:00.

## Flow
Schedule (slots in CONFIG, Asia/Manila) → is a slot due? → Google Drive: oldest video in To Post → build the caption from its sidecar `.txt` (fallback: file name + default hashtags) → Facebook Reels API **start → upload (rupload) → finish/publish** → post the first comment → move the video and `.txt` files to Posted/Failed → Telegram report (80-character caption preview).

## Nodes
Schedule Trigger, Set (CONFIG), IF, Google Drive, Code, HTTP Request (Graph API v21.0), Telegram

## Credentials you need (add in n8n → Credentials)
Google Drive OAuth2, Facebook Page access token (HTTP header auth), Telegram

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Open **CONFIG** and replace every `PUT_...` value: the folder IDs, Page ID, Telegram chat ID and posting slots.
3. Pick your credentials in the Drive, HTTP and Telegram nodes.
4. Test with one short video in To Post, then activate.

> Safe by default: imported inactive, no credentials in the file. The logic is covered by 12 unit tests.
