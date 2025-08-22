# ngrok (Public HTTPS for Local Dev)

ngrok exposes `http://localhost:8000` as a temporary **HTTPS** URL.

## Install

- Windows/macOS/Linux: https://ngrok.com/download
- Log in and set your auth token (one-time), e.g.:

```bash
ngrok config add-authtoken <YOUR_NGROK_TOKEN>
```

## Run

```bash
ngrok http http://localhost:8000
```

Copy the HTTPS URL it prints:

```
https://<SUBDOMAIN>.ngrok-free.app
```

## Update Pub/Sub subscription

Every time the URL changes:

```bash
gcloud pubsub subscriptions update gmail-notify-sub \
  --push-endpoint="https://<SUBDOMAIN>.ngrok-free.app/hooks/pubsub"
```

## Inspect traffic

Open http://127.0.0.1:4040 to see incoming POSTs to `/hooks/pubsub`.