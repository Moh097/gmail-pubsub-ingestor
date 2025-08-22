# Troubleshooting

## Docker

- **Named pipe error / engine not found**: Start Docker Desktop.
- **Compose `version:` warning**: Remove the `version:` key from YAML.

## OAuth

- **/admin/auth_url 500 (missing client_secret.json)**  
  Put `secrets/client_secret.json` and ensure:
  ```
  GMAIL_CLIENT_SECRETS_FILE=/secrets/client_secret.json
  ```

- **Access blocked (testers only)**  
  Wrong project or missing Test user. Fix consent screen in the same project:
  - External user type
  - Add your account to Test users
  - Use the same OAuth client JSON in `/secrets`

## Watch / Pub/Sub

- **/admin/watch → 404 notFound (test message)**  
  Topic path wrong or topic missing. Create topic in the same project and set:
  ```
  PUBSUB_TOPIC=projects/<GCP_PROJECT_ID>/topics/gmail-notify
  ```

- **/admin/watch → 403 forbidden (test message)**  
  Missing IAM on the topic. Grant:
  ```bash
  gcloud pubsub topics add-iam-policy-binding projects/<GCP_PROJECT_ID>/topics/gmail-notify \
    --member="serviceAccount:gmail-api-push@system.gserviceaccount.com" \
    --role="roles/pubsub.publisher"
  ```

- **No automatic updates after Enable Watch**  
  Subscription is PULL or wrong endpoint. Convert/update:
  ```bash
  gcloud pubsub subscriptions update gmail-notify-sub \
    --push-endpoint="https://<NGROK>.ngrok-free.app/hooks/pubsub"
  ```

## ngrok

- New URL each run → update the subscription push endpoint.
- Check inspector at http://127.0.0.1:4040.

## Polling

Enable safety net:

```yaml
ENABLE_POLLING=true
POLL_INTERVAL_SECONDS=30
```