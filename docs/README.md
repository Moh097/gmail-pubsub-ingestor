# Gmail → LLM Router (Auto-Classify & Archive)

This app watches a Gmail inbox, classifies new emails (Quotation / Invoice / Other),
saves them as `.txt` files by category/date, and updates a live UI in real time.

## Modes

- **Polling** (simple): No Google Cloud required. Manual or scheduled fetch.
- **Push (recommended)**: Gmail → Pub/Sub → your HTTPS endpoint (ngrok or a stable domain).

## What you get

- Python/FastAPI backend, HTML/CSS/JS UI.
- Dockerized for easy server deploy.
- Two ingestion paths (poll/push).
- Clear, direct docs for each step.

## Start here

1. [SETUP-LOCAL.md](SETUP-LOCAL.md) – run the app with Docker.
2. [ENVIRONMENT.md](ENVIRONMENT.md) – configure `.env`.
3. [OAUTH-GOOGLE.md](OAUTH-GOOGLE.md) – create OAuth + authorize Gmail.
4. Choose your ingest mode:
   - Simple: [POLLING-MODE.md](POLLING-MODE.md)
   - Real-time: [PUSH-MODE-PUBSUB.md](PUSH-MODE-PUBSUB.md) (+ [NGROK.md](NGROK.md))
5. Keep it fresh: [WATCH-RENEWAL.md](WATCH-RENEWAL.md).
6. If stuck: [TROUBLESHOOTING.md](TROUBLESHOOTING.md) and [FAQ.md](FAQ.md).

## Architecture (push mode)

```
Gmail ──(watch/push)──► Pub/Sub Topic ──(push)──► /hooks/pubsub (your app)
└───────────── refresh weekly ─────────────┘
app pulls message → classify → save .txt → broadcast to UI
```