# Authentication API

Base path: `/auth`. All endpoints return JSON except successful logout (204).

## Register

`POST /auth/register`

```json
{
  "username": "Player_One",
  "email": "player@example.com",
  "password": "use-a-long-unique-password"
}
```

Password minimum is 12 characters. Usernames are 3–32 ASCII letters, digits or underscores. The server hashes passwords using Argon2id.

`email` is optional and is stored as supplied but not verified. Do not use it as a recovery factor until verification and recovery exist; see Current limitations.

## Login

`POST /auth/login`

```json
{ "username": "Player_One", "password": "use-a-long-unique-password" }
```

Successful registration/login returns a one-time opaque bearer token and expiry. Store it securely; never put it in a URL or logs.

## Current player

`GET /auth/me`

Header: `Authorization: Bearer <token>`

## Logout

`POST /auth/logout`

Header: `Authorization: Bearer <token>`

Revokes the presented session.

## Linked identities

Discord and Steam linking are implemented, and both require provider-backed proof of ownership:

- **Steam** uses OpenID. Core verifies the signed assertion server-side, rejects replayed assertions, and prevents one Steam identity from being actively linked to more than one player account.
- **Discord** uses the OAuth2 authorization-code flow. The website creates a short-lived state challenge bound to the signed-in session, validates the callback issuer, and forwards the code to Core. The requested scope is `identify` only, and Discord access tokens are not stored.

Neither flow links an identity by username or display name alone. The website drives both flows, so players never call Core directly to link an account; the Core handlers are in `src/routes/steam-link.ts` and `src/routes/discord-link.ts`.

## Current limitations

- Email verification and password reset are not implemented. Until they are, an account email cannot be used to recover access, and a player who forgets their password has no self-service path.
- Multi-factor authentication is not implemented.
- Tokens are opaque and stored as SHA-256 hashes; sessions expire after seven days.
- Authentication is a foundation, not a complete production identity service.
