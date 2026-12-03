# X OAuth 2.0 (Authorization Code + PKCE)

This branch adds OAuth 2.0 user-context authentication for new X connections while retaining OAuth 1.0a token handling for existing integrations.

## Environment

Configure these variables on the Postiz backend:

- `X_CLIENT_ID`: X OAuth 2.0 client ID.
- `X_CLIENT_SECRET`: X OAuth 2.0 client secret for a confidential client. Keep it server-side; never expose it in frontend configuration.
- `X_URL`: optional public Postiz base URL. If omitted, `FRONTEND_URL` is used.

For this deployment, the callback URL must be registered exactly as:

```
https://postz.custodianholdings.co/integrations/social/x
```

The OAuth 2.0 authorization request uses PKCE (S256) and requests:

- `tweet.read`
- `tweet.write`
- `users.read`
- `media.write`
- `offline.access`
- `like.read`

Do not commit client credentials to Git. Add them through the deployment's secret/environment-variable manager.

## Compatibility

- When `X_CLIENT_ID` is present, new X connections use OAuth 2.0.
- If `X_CLIENT_ID` is absent, the legacy OAuth 1.0a connection flow remains available for older developer apps.
- Stored OAuth 1.0a access-token pairs continue to use the existing signing path.
- OAuth 2.0 access and refresh tokens are tagged internally so API calls and refresh handling can distinguish them without changing the database schema.

## Validation before deployment

Test the full flow against an X developer app configured as a confidential web app:

1. Authorize and connect an X account.
2. Confirm account identity/profile fields are stored.
3. Publish a text-only post.
4. Publish an image post.
5. Publish a video post, including chunked upload.
6. Exercise analytics, mentions, replies, and other account actions used by the UI.
7. Force an expired access token and verify refresh-token rotation is persisted.
8. Reconnect the same account and confirm no duplicate/stale connection is created.

This branch is not approved for production deployment until the checks above pass.
