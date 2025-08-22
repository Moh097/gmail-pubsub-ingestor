# Gmail Watch Renewal

Gmail watches expire in ~7 days. Re-register regularly.

## Manual refresh

```bash
curl -X POST http://localhost:8000/admin/watch
```

## Auto-refresh on app startup (optional)

Add this to your FastAPI app:

```python
from .db import SessionLocal
from .gmail_client import ensure_watch
from .settings import settings

@app.on_event("startup")
async def _auto_watch():
    if settings.PUBSUB_TOPIC:
        db = SessionLocal()
        try:
            ensure_watch(db)
        finally:
            db.close()
```

## Cron/Task Scheduler

Linux/macOS (cron):

```bash
*/60 * * * *   curl -s -X POST http://localhost:8000/admin/watch >/dev/null
```

Windows (Task Scheduler):

- Action: `curl.exe`
- Args: `-s -X POST http://localhost:8000/admin/watch`
- Trigger: Daily, repeat every 1 day (or hourly)