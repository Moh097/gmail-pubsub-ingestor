# Google OAuth (Consent + Client)

You need an OAuth client and consent screen in **the same Google Cloud project**.

## 1) Enable APIs

```bash
gcloud config set project <GCP_PROJECT_ID>
gcloud services enable gmail.googleapis.com pubsub.googleapis.com
```

## 2) OAuth consent screen

Console → Google Auth Platform → OAuth consent screen

- User Type: External
- App info: fill in (name, support email)
- Scopes: add `https://www.googleapis.com/auth/gmail.readonly`
- Test users: add the Gmail account you'll sign in with
- Publish to testing (not Draft)

## 3) OAuth client (Web Application)

Console → APIs & Services → Credentials → Create OAuth client ID

- Application type: Web application
- Authorized redirect URIs:
  ```
  http://localhost:8000/oauth2/callback
  ```
- Download JSON → save as:
  ```
  secrets/client_secret.json
  ```

## 4) Wire it to the app

`.env`:

```
GMAIL_CLIENT_SECRETS_FILE=/secrets/client_secret.json
OAUTH_REDIRECT_URI=http://localhost:8000/oauth2/callback
```

Restart:

```bash
docker compose restart app
```

## 5) Authorize

Open the app → Authorize Gmail (or GET `/admin/auth_url` and open the URL)

Use the test user you added. After consent, verify:

```bash
docker compose exec app sh -lc "ls -l /data/token.json"
```

If you see "Access blocked: app not verified" you're either using the wrong project/client JSON, or you didn't add the account to Test users.