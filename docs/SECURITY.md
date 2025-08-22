# Security Notes

- Treat `secrets/client_secret.json` as sensitive. Don't commit it.
- Rotate your OAuth client secret periodically in Google Cloud.
- Free ngrok URLs are public; don't expose admin endpoints in production.
- For production: use a **stable HTTPS** (Cloud Run, App Engine, or paid ngrok domain).
- Limit Gmail scope to **readonly** for ingestion:
  `https://www.googleapis.com/auth/gmail.readonly`
- Validate incoming Pub/Sub pushes (OIDC) in production:
  - Create a service account for push
  - Configure subscription with OIDC
  - Verify token audience in the app

# FAQ

**Q: Do I need Google Cloud for polling?**  
A: No. Polling works with just OAuth. Push requires Pub/Sub.

**Q: Why do I still need to click Poll Now after Enable Watch?**  
A: Because your Pub/Sub subscription is PULL or points to the wrong URL. Convert to PUSH and set it to your HTTPS endpoint.

**Q: ngrok URL changed; nothing works.**  
A: Update the subscription:

```bash
gcloud pubsub subscriptions update gmail-notify-sub \
  --push-endpoint="https://<NEW>.ngrok-free.app/hooks/pubsub"
```

**Q: Watch stopped working after a week.**  
A: Watches expire. Re-register via `/admin/watch` or schedule it.

**Q: Which Gmail label set is watched?**  
A: By default INBOX. If your filters auto-archive, you won't get events. Adjust the watch labels in settings or ensure mail lands in INBOX.

**Q: Can I run both push and polling?**  
A: Yes. Polling can be a safety net (`ENABLE_POLLING=true`).