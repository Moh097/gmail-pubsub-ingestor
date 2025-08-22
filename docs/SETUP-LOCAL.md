# Local Setup (Docker)

## Requirements

- Docker Desktop (Linux containers)
- Git
- A Google account for testing

## Repo structure (expected)

```
repo/
├─ backend/ # FastAPI app (code)
│  └─ app/static/ # UI files (mounted read-only)
├─ archive/ # output .txt files (mounted to /archive)
├─ data/ # sqlite + token.json (mounted to /data)
├─ secrets/ # put client_secret.json here (mounted to /secrets)
├─ docs/ # this folder
├─ .env # your environment (see ENVIRONMENT.md)
├─ .env.example # template
└─ docker-compose.yml
```

## docker-compose.yml (minimal)

```yaml
services:
  app:
    build:
      context: .
      dockerfile: backend/Dockerfile
    env_file: .env
    ports:
      - "8000:8000"
    volumes:
      - ./backend/app/static:/app/app/static:ro
      - ./secrets:/secrets
      - ./data:/data
      - ./archive:/archive
    restart: unless-stopped
```

Tip: Remove any top-level `version:` key (Compose v2 ignores it and prints a warning).

## Bring it up

```bash
docker compose up --build
# then browse http://localhost:8000
```

## Sanity checks

- `GET /health` → `{ "ok": true }`
- UI loads at http://localhost:8000
- Static assets 200/304