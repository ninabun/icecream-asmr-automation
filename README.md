# Icecream ASMR Auto Post — Workflow Automation

An end-to-end automation that publishes a daily AI-generated dog ASMR Reel to Instagram, with a human approval step and no manual file handling.

**Live result:** Instagram [@icecream.852](https://www.instagram.com/icecream.852/)
**Owner role:** product design, infrastructure setup, Meta app authorisation, workflow design and testing

## What it does

1. Every day at 06:00 HKT, a new 12-second vertical ASMR video is generated featuring the same dog character, 雪糕.
2. The video is sent to the owner for approval with a proposed caption: `#ASMR #<item> #dogasmr`.
3. The owner replies with one word: 「出」 (publish).
4. The system copies the video directly to a self-hosted video library on a VPS, updates the n8n workflow, triggers it, waits for Meta to process the Reel, publishes it, verifies the result, and reports the media ID.
5. The workflow is then deactivated to prevent duplicate posting.

No login password is shared. Publishing uses Meta's official Instagram API with a revocable token stored inside n8n.

## Architecture

```mermaid
flowchart LR
    A[Daily 06:00 schedule] --> B[Generate ASMR video]
    B --> C[Owner approval in chat]
    C -->|出| D[Copy video to VPS nginx library]
    D --> E[Update n8n workflow via API]
    E --> F[Webhook trigger]
    F --> G[Meta: create Reel container]
    G --> H[Wait 60 seconds]
    H --> I[Meta: publish container]
    I --> J[Verify execution + media ID]
    J --> K[Deactivate workflow]
```

## Components

| Layer | Technology | Purpose |
|---|---|---|
| Video generation | AI video model with character reference photos | Consistent dog character, ASMR sound matched to action |
| Scheduling | Daily 06:00 HKT job | One new video prepared every morning |
| Approval | Chat message | Human-in-the-loop quality and caption check |
| Video hosting | Hostinger VPS + Docker + nginx | Public video URL that Meta can fetch; files stay under owner's control |
| Private transfer | Tailscale + SSH key | Direct copy to VPS without third-party file hosts |
| Automation | Self-hosted n8n on the same VPS | Orchestrates container creation, wait, publish, retry |
| Publishing | Meta Instagram Graph API (Unified Login) | Official Reel publishing for a Business account |
| Control | n8n REST API with API key in secure vault | Update video URL/caption, activate, trigger, verify, deactivate |

## n8n workflow

Workflow name: **Icecream ASMR Auto Post**

```text
Webhook Trigger (icecream-auto-post)
  -> HTTP Request: POST graph.facebook.com/v21.0/<ig-id>/media
       body: video_url, caption, media_type=REELS
       auth: Header Auth (Bearer token, stored in n8n only)
  -> Wait 60s
  -> HTTP Request1: POST graph.facebook.com/v21.0/<ig-id>/media_publish
       body: creation_id = {{ $json.id }}
       retry on fail: 10 tries, 30s apart
```

Key design points:

- `creation_id` is taken from the previous node's output (`{{ $json.id }}`), so no manual ID copying.
- A Wait node plus retry handles Meta's "media not ready for publishing" processing delay.
- The schedule trigger inside n8n is disconnected; publishing is triggered only after owner approval, then the workflow is deactivated to prevent duplicates.

## Problems solved during build

- **Meta could not fetch the video (HTTP 401):** links from cloud storage and Google Drive require login/redirects that Meta's fetcher cannot follow. Solved by self-hosting the video library with nginx on the VPS, giving Meta a direct public MP4 URL.
- **Wrong API host:** a Unified Login token must call `graph.facebook.com`, not `graph.instagram.com`. The error only became clear after testing both routes.
- **Tester invite not visible in the mobile app:** Instagram Tester invites only appear on instagram.com web settings.
- **File permissions:** videos copied into the nginx container needed `chmod 644`, otherwise nginx returned 403.
- **No execute-by-ID in this n8n version:** added a Webhook Trigger and call it over the private Tailscale HTTPS address instead.
- **Duplicate posting risk:** workflow is activated only for the approved publish, then deactivated immediately after verification.

## Security

- Instagram password is never shared; Meta OAuth token lives only in n8n Header Auth and can be revoked.
- n8n API key is stored in a secure vault, never in chat, code, or this repo.
- VPS access is by SSH key over a private Tailscale network; n8n API is reached over Tailscale Serve HTTPS, not exposed publicly.
- Video files are hosted on the owner's own VPS, not uploaded to unknown third-party hosts.

## Results

- Rainbow sand Reel published: media ID `18125926916076878`
- Crystal strawberry Reel published fully automatically after one-word approval: media ID `18108468713560620`
- Crystal ball Reel published fully automatically after one-word approval: media ID `18003572822828708`
- Daily cadence: one new ASMR format per day, rotating cutting, kinetic sand, slime, honey, ice, soap and other triggers researched from popular ASMR formats.

## Skills demonstrated

Workflow automation (n8n), API integration (Meta Graph API, n8n REST API), Linux VPS administration, Docker, nginx, SSH key authentication, Tailscale private networking, webhook design, error handling and retry logic, human-in-the-loop product design, and end-to-end delivery from idea to a live public channel.
