# YouTube Shorts Bot (Telegram → Clips → Review → YouTube)

**Type:** Workflow + processing service (60 nodes)

Send a long video to a Telegram bot and pick a mode with the inline buttons. A processing service cuts it into vertical 9:16 Shorts. Each Short comes back to Telegram as a preview with **Approve / Reject / Edit title** buttons. Approved Shorts are uploaded to YouTube as **Private**, and the bot confirms with the link.

## Flow
Telegram Trigger → classify the update (video / button / text) → file-size check (Telegram bot limit) → confirm and choose a mode → send the file to the processing API (`/jobs`) → poll with Wait until done or timed out → split the rendered Shorts → send a preview for review → approve / reject / edit the title (`/decision`, `/edit-request`) → download the approved Short → **YouTube upload (Private)** → mark it published → Telegram confirmation. Errors in each step reply to the user, and a failed upload restores the preview.

## Nodes
Telegram Trigger, Code, Switch, IF, Telegram, HTTP Request, Wait, YouTube

## Credentials you need (add in n8n → Credentials)
Telegram API, YouTube OAuth2

## Requirements
A video-processing service reachable from n8n at `http://shorts-processor:8090` (a Docker sidecar running ffmpeg) with the endpoints `/jobs`, `/jobs/{id}`, `/jobs/select-mode`, `/jobs/{id}/shorts/{n}/file|decision|edit-request`. Change the base URL in the HTTP nodes to match your service.

## How to use
1. In n8n: **Workflows → Import from file** → `workflow.json`.
2. Pick your Telegram and YouTube credentials.
3. Start the processing service, send the bot a short test video, then activate.

> Safe by default: imported inactive, uploads are **Private** only, and nothing is published without your tap in Telegram.
