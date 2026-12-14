# 0007: Identity and server-side sessions

**Status:** Accepted (not yet implemented: the authentication service still puts a signed token in the cookie and stores no sessions)

## Context

People should be able to start designing without signing up, keep their work when they later sign in, and never give Crossly a password. The other services need to know whose data they handle, and nothing more.

## Decision

**Who a client is**

- A client is a guest or signed in with Google. There are no passwords anywhere in Crossly.
- Every browser gets its own guest space, an anonymous client id, on first use and keeps it.
- Signing in with an account for the first time turns the guest space into the account: same client id, all work stays.
- Signing in with an account that already exists switches the browser to it. The guest space stays untouched and comes back on sign-out.
- Signing out returns to the browser's guest space, or a fresh one if the guest space became the account.
- Spaces are never merged. Work is lost only if a guest's browser data is cleared.

**Sessions**

- The cookie `crossly_session` holds a random session id. The authentication service stores the sessions.
- It keeps `clients` (every client id), `identities` (which client a provider account belongs to, one account to exactly one client) and `sessions` (hash of the session id, the client in use, the browser's guest space, sliding expiry).
- Guest sessions slide for one year with no absolute limit. Signed-in sessions slide for 30 days.

**Other services**

- Every other service forwards the cookie to the authentication service and gets back only a client id. It answers 401 when the session is not valid and 503 when the authentication service cannot be reached.
- They cannot tell guests from signed-in clients, so a new sign-in provider changes only the authentication service.
- This was chosen over verifying tokens in each service or in a gateway: the logic stays in one place, nothing secret is shared, any ingress works and sessions can be revoked.

**What the editor tells the person**

- A permanent guest-mode banner: work is saved only in this browser and can be lost; sign in to keep it.
- A note on the sign-in button: with an existing account, guest work stays separate.
- A one-time notice after switching to an existing account, which the authentication service reports.

**Security**

- Session ids have at least 128 random bits, and only their hash is stored.
- The cookie is `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, with no `Domain`.
- A new session id at sign-in and sign-out. Signing out deletes the session.
- Google sign-in uses `state` and PKCE. Changes happen only through POST, PATCH and DELETE.
- The session check is reachable only by the services.
- Session ids are never logged. Neither is the code or state of the Google callback, which telemetry would otherwise record as part of the address.
- Creating guests is rate limited later.

**Operations**

- The service runs two replicas, and its database is backed up before it holds real accounts.
- A person's data is deleted on request by a written manual procedure.
- Later, a clean-up job asks for anonymous clients inactive for a long time, asks every other service whether it has data for them, and deletes only those no service knows, never one with a live session. Each service then offers one internal check, "do you know client X?".

## Consequences

- Every authenticated request costs one call to the authentication service, and fails when it is down.
- The authentication service has to move from signed tokens to stored sessions before it is deployed.
