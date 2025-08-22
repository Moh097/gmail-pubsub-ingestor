# Push Mode (Gmail → Pub/Sub → Your HTTPS)

This enables real-time ingestion. Gmail sends changes to your **Pub/Sub topic**,
which pushes to your app’s `/hooks/pubsub` endpoint.

## 0) Prereqs

- OAuth done (you have `/data/token.json`)
- App is running locally at `http://localhost:8000`
- You have a **public HTTPS** URL to your app (use ngrok for dev)

## 1) Start ngrok (HTTPS → your local app)

Follow [NGROK.md](NGROK.md) to install and run:

```bash
ngrok http http://localhost:8000
# copy: https://<SUBDOMAIN>.ngrok-free.app
```

Set:

```
ENDPOINT=https://<SUBDOMAIN>.ngrok-free.app/hooks/pubsub
```

Keep ngrok running.

## 2) Create topic + grant Gmail publisher

```
PROJECT=<GCP_PROJECT_ID>
TOPIC=gmail-notify

gcloud config set project $PROJECT
gcloud services enable pubsub.googleapis.com gmail.googleapis.com

# Create topic (noop if exists)
gcloud pubsub topics create $TOPIC --quiet || true

# CRITICAL: allow Gmail to publish
gcloud pubsub topics add-iam-policy-binding projects/$PROJECT/topics/$TOPIC \
  --member="serviceAccount:gmail-api-push@system.gserviceaccount.com" \
  --role="roles/pubsub.publisher"

# Verify
gcloud pubsub topics get-iam-policy projects/$PROJECT/topics/$TOPIC \
  --format="table(bindings.role, bindings.members)"
```

Your `.env` must have the full topic path:

```
PUBSUB_TOPIC=projects/<GCP_PROJECT_ID>/topics/gmail-notify
```

Restart the app.

## 3) Create/convert subscription to PUSH at your endpoint

```
SUB=gmail-notify-sub

# If sub exists: update; else: create
gcloud pubsub subscriptions describe $SUB >/dev/null 2>&1 \
  && gcloud pubsub subscriptions update $SUB --push-endpoint="$ENDPOINT" \
  || gcloud pubsub subscriptions create $SUB --topic=$TOPIC --push-endpoint="$ENDPOINT"

# Verify endpoint
gcloud pubsub subscriptions describe $SUB \
  --format="yaml(pushConfig.pushEndpoint)"
```

Free ngrok URLs rotate. Each time it changes:

```bash
gcloud pubsub subscriptions update gmail-notify-sub \
  --push-endpoint="https://<NEW>.ngrok-free.app/hooks/pubsub"
```

## 4) Register/refresh Gmail watch

In the UI click **Enable Watch** (or):

```bash
curl -X POST http://localhost:8000/admin/watch
```

Expected: JSON with historyId & expiration.  
Watches expire in ~7 days – re-register periodically (see WATCH-RENEWAL.md).

## 5) Smoke test the push path

```bash
gcloud pubsub topics publish $TOPIC --message='{"historyId":"123"}'
```

You should see a POST to `/hooks/pubsub` in the ngrok inspector: http://127.0.0.1:4040.

## 6) Real flow

Send an email to the authorized account (must land in INBOX).  
You'll see:

- ngrok: POST to `/hooks/pubsub`
- app logs: `POST /hooks/pubsub 200, processed: N`
- UI: a new card appears
- disk: a .txt under the category/date path