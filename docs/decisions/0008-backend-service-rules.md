# 0008: Rules every backend service follows

**Status:** Accepted

## Context

The services are separate repositories that must behave alike, so that one can be built by copying another and an operator can run them all the same way.

## Decision

The preferences service is the template: copy its structure, its `CONTRIBUTING.md` rules, its CI, its `deploy/` folder and its telemetry. These are the rules that hold across repositories.

**Shape**

- TypeScript on Node with Express 5, tested with mocha and chai.
- `crossly-<service>` names the image, the Kubernetes objects, the manifest artifact and the Secret. The API is under `/api/v1/<service>`.
- The container listens on port 8080, with `/health` for liveness and `/ready` for readiness. Health checks cover only the service and its own database.
- Two replicas.
- Settings come only from environment variables, with no defaults in code: a missing setting stops the service at startup with its name.
- Secrets are never committed. Nothing is shared between services: each has its own Secret.
- Telemetry is OpenTelemetry, off until a deployment turns it on.
- Contracts carry only what clients need. Their version is raised by hand, and CI refuses a change without it.

**Databases**

- Each service has its own database server, shared by its replicas. The operator provides the server; the service creates and changes everything inside it.
- Postgres for authentication and preferences, whose data is small and structured. MongoDB for patterns, which stores large nested documents.
- Migrations run at startup, before the service listens, with a small runner of our own: a ledger of what was applied, a lock so that only one instance migrates while the others wait, files in name order, forward only.
- On Postgres each migration is SQL applied in a transaction, under an advisory lock. MongoDB runs standalone, without transactions: the lock is a document, every step must be idempotent and the ledger entry is written after the step.
- Expand, then contract: a change first only adds. Removing what is unused is a later, separate change.

**Production**

- Every merge to `main` goes to production. There are no coordinated releases, so old and new versions run side by side during a rollout. An API changes only by adding; a breaking change is a new version next to the old one.
- No rollbacks: a bad version is fixed by a new pull request, a revert included.
- No start order between services. A request that needs a missing service fails with a clear status and recovers by itself. A service whose own database is down at startup exits and is restarted.
- No feature flags for now.

## Consequences

- A new service starts as a copy, not a design.
- A rule that changes here has to be applied in every service.
