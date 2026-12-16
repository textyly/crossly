# 0007: Identity and server-side sessions

**Status:** Accepted (implemented in the authentication service; the editor and the patterns service still follow the earlier design)

## Context

People should be able to start designing without signing up, keep their work when they later sign in, and never give Crossly a password. The other services need to know whose data they handle, and nothing more.

## Decision

**Who a client is**

- A client is a guest or signed in with Google. There are no passwords anywhere in Crossly.
- A browser gets an anonymous client id on first use and keeps it.
- Signing in with an account for the first time turns the guest into the account: same client id, all work stays.
- Signing in as a guest with an account that already exists changes nothing until the person agrees. The browser then switches to the account, and the guest's work is left behind.
- Signing out deletes the session, and the browser becomes a new guest. A guest has nothing to sign out of.
- Accounts are never merged. A guest's work is lost if the browser's data is cleared.

**Sessions**

- The cookie `crossly_session` holds a random session id. The authentication service stores the sessions.
- It keeps `clients` (every client id), `identities` (which client a provider account belongs to, one account to exactly one client), `sessions` (hash of the session id, client id, sliding expiry) and the sign-ins under way.
- Sessions of guests and accounts slide for one year, with no absolute limit.

**Other services**

- Every other service forwards the cookie to the authentication service and gets back the client id and whether it is a guest. It acts on the client id. It answers 401 when the session is not valid and 503 when the authentication service cannot be reached.
- A new sign-in provider changes only the authentication service.
- This was chosen over verifying tokens in each service or in a gateway: the logic stays in one place, nothing secret is shared, any ingress works and sessions can be revoked.

**What the editor tells the person**

- A permanent guest-mode banner: work is saved only in this browser and can be lost; sign in to keep it.
- Before switching to an account that already exists, a question: the guest's work will be left behind.

**Security**

- Session ids have at least 128 random bits, and only their hash is stored.
- The cookie is `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, with no `Domain`.
- A new session id at sign-in and sign-out. Signing out deletes the session.
- Google sign-in uses `state` and PKCE. Changes happen only through POST, PUT, PATCH and DELETE, and only from the site's own address.
- The session check is reachable only by the services.
- Session ids are never logged. Neither is the code or state of the Google callback, which telemetry would otherwise record as part of the address.
- Limiting how fast one visitor can create guests is left to the entrance of a deployment.

**Operations**

- The service runs two replicas, and its database is backed up before it holds real accounts.
- A person's data is deleted on request by a written manual procedure.
- Later, a clean-up job asks for anonymous clients inactive for a long time, asks every other service whether it has data for them, and deletes only those no service knows, never one with a live session. Each service then offers one internal check, "do you know client X?".

## Consequences

- Every authenticated request costs one call to the authentication service, and fails when it is down.
- The editor and the patterns service have to follow this design before the first release.
