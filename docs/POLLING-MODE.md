# Polling Mode (no Google Cloud setup required)

## Manual poll

- Click **Poll Now** in the UI (or):

```bash
curl -X POST http://localhost:8000/admin/poll-now
```

The app pulls recent messages from Gmail, classifies, saves .txt under:

```
archive/<quotation|invoice|other>/YYYY/MM/DD/...
```

## Background polling (automatic)

Enable it in `.env`:

```env
ENABLE_POLLING=true
POLL_INTERVAL_SECONDS=30
```

Restart:

```bash
docker compose restart app
```

Now it fetches every 30s and updates the UI without any button presses.

## When to use polling

- Quick start, no Pub/Sub/HTTPS endpoint available.
- As a safety net even if you use push (recommended).