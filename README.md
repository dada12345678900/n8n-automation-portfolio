# n8n Automation Portfolio

Automations for **Meta ads, e-commerce and content** — built in [n8n](https://n8n.io): triggers, API integrations, AI agents and human-approval steps.

| Project | Type | What it does |
|---|---|---|
| [AI Media Buyer Agent](./ai-media-buyer) | AI Agent | Chat with your Meta ad account in Telegram. |
| [Meta Ads Daily Report](./meta-ads-daily-report) | Workflow | Every morning, campaign and ad metrics (spend, ROAS, CPA, CTR, hook rate) are pulled from Meta and written to Google Sheets. |
| [Weekly AI Client Summary](./meta-ads-weekly-summary) | AI Workflow | Every Monday, AI reads the week's ad numbers and emails a plain-English summary: what worked, what to cut, where to scale. |
| [Competitor Ad Spy](./competitor-ad-spy) | AI Workflow | Weekly scrape of competitors' long-running Meta Ad Library ads; AI extracts hooks and angles into a creative brief. |
| [Lead Ads Instant Follow-up](./lead-ads-instant-followup) | Workflow | New Facebook Lead Ad → AI scores the lead → logged to a sheet/CRM → instant follow-up email; hot leads ping the team. |
| [Shopify Abandoned Cart + Order Alerts](./shopify-abandoned-cart) | Workflow | Checkout started but unpaid after a wait → recovery email. |
| [Long Video → Shorts with Approval](./video-to-shorts) | Workflow | New long video is sent to a clipping API, clips are approved in Telegram, approved clips get AI titles and captions. |
| [Shorts Uploader + Cloud Backup](./shorts-uploader) | Workflow | Scheduled YouTube Shorts upload (checks ≤60s and vertical), backup to Dropbox, verifies both, then deletes the local file to save storage. |
| [Weekly Shorts Analytics](./shorts-analytics) | Workflow | Every Monday, YouTube Analytics per video (views, watch time, average view %) is appended to a sheet to learn what keeps viewers watching. |
| [YouTube Shorts Bot](./youtube-shorts-bot) | Workflow | Send a long video to a Telegram bot; it is cut into vertical Shorts, each previewed with Approve/Reject/Edit-title buttons, and approved ones are uploaded to YouTube (Private). |
| [Drive → Facebook Reels Auto-Poster](./facebook-reels-autoposter) | Workflow | Drop a video in a Google Drive folder; it is posted as a Facebook Reel at the next slot, with the caption and first comment from sidecar .txt files, then filed and reported in Telegram. |

## Principles
- **Human approval** on anything that spends money or sends messages.
- **No secrets in this repo** — credentials are added in your own n8n instance.
- Every workflow imports **inactive**.

## Import
n8n → Workflows → *Import from file* → choose a `workflow.json`.
