# Environment Variables

Create `.env` in the repo root (or copy `.env.example`).

```env
# --- Core ---
DATABASE_URL=sqlite:////data/app.db
GMAIL_CLIENT_SECRETS_FILE=/secrets/client_secret.json
OAUTH_REDIRECT_URI=http://localhost:8000/oauth2/callback

# Where .txt files are stored (mounted path)
ARCHIVE_ROOT=/archive
ARCHIVE_SPLIT_BY_DATE=true

# --- Ingest modes ---
# (Leave empty for pure polling)
PUBSUB_TOPIC=

# Background polling safety net (optional)
ENABLE_POLLING=false
POLL_INTERVAL_SECONDS=30
```

## Notes

- `GMAIL_CLIENT_SECRETS_FILE` must point to the mounted JSON inside the container.
- `OAUTH_REDIRECT_URI` must match exactly what you configure in Google Cloud.
- `PUBSUB_TOPIC` is required only for push mode (see `PUSH-MODE-PUBSUB.md`).
- Toggle `ENABLE_POLLING=true` if you want auto-fetch even without push.

## Restart after changes

```bash
docker-compose restart
```