# Plan

How Crossly goes from "runs from source on a developer machine" to "anyone can run it, and a public test instance is online". Progress is tracked by ticking boxes in this file; history lives in `git log`. Work is organised in vertical slices ([decision 0005](docs/decisions/0005-deliver-in-vertical-slices.md)); detailed tickets, acceptance checks and facts are in the [`crossly-delivery` skill](.claude/skills/crossly-delivery/SKILL.md), and tickets are GitHub issues on the project board, created when work on them starts.

**Current focus: slice S0 (editor image to a public URL).**

## Where things stand

Done and working from source:

- [x] Client identity: guest sessions and Google sign-in, with one stable client identifier that never changes when someone signs in
- [x] Versioned REST APIs (`/api/v1`) for authentication, preferences and patterns, with published TypeScript contract packages
- [x] The editor talks to the new backend through cookie-based sessions
- [x] Dual-view editor with a "fill every square with cross stitches" feature and a grid-size readout
- [x] Resource measurements against an existing web editor (reported in the paper)

Not done: the editor does not yet use the current authentication addresses, the patterns service is not containerised, nothing is packaged for others, and there is no release yet.

## Phase 1: Front door

- [x] This repository published, with a README that states the real status
- [x] Organisation profile page published
- [x] This repository pinned on the organisation page

## Delivery slices

Each slice is deployable and proves one more link of the chain. The public test instance is for testing, not production.

### S0: Editor image to a public URL

Proves the whole pipeline: merge, test, image, registry, cluster, public URL. The editor shows its toolbars but stays inactive, because it has no backend yet.

- [x] Editor container image and CI (tests on pull requests; multi-architecture image published on every merge to `main`)
- [x] Kubernetes manifests for the editor, kept in the editor repository (`deploy/k8s`) and published with each image as an OCI artifact
- [ ] Cluster namespace with quotas and a default-deny network policy
- [ ] Cluster pulls and applies the manifests (Flux), and picks up each new published version automatically (see [decision 0003](docs/decisions/0003-pull-based-deployment.md))
- [ ] Public URL routed to the cluster; a merge to `main` reaches it with no manual step

The last three items are carried out by whoever operates an instance. Their state is recorded by that operator and cannot be derived from this repository, so they stay unchecked here.

### S1: Authentication, database and routing

- [ ] Editor uses relative backend URLs behind one reverse proxy (see [decision 0002](docs/decisions/0002-single-origin.md))
- [x] Authentication service moves to stored sessions ([decision 0007](docs/decisions/0007-identity-and-sessions.md))
- [x] Authentication service follows the service rules ([decision 0008](docs/decisions/0008-backend-service-rules.md)): no default secrets, port 8080, telemetry
- [x] Authentication service image and CI; Postgres; secrets created by the operator
- [ ] The editor renders with a guest session, from one `POST /api/v1/auth/session`

### S2: Preferences and patterns

- [ ] Preferences and patterns services (images, CI, Mongo)
- [ ] The patterns service asks authentication whose session it is, instead of reading a token
- [ ] Saving and loading a pattern works end to end
- [ ] Preferences are saved and read through the public URL, and survive a restart
- [ ] Preferences: `docker compose up` runs it with authentication, and its integration tests use the real service

### S3: Google sign-in

- [ ] A listed test user can sign in and keeps their client identifier
- [ ] The editor signs in through the current addresses, and asks before switching to an existing account (`?signIn=confirm`)
- [ ] The authentication database is backed up before it holds real accounts

### S4: Packaging for others

- [ ] A single `CROSSLY_PUBLIC_URL` setting replaces the separate UI, CORS and OAuth callback URLs
- [ ] One command starts the whole stack with Docker Compose
- [ ] An end-to-end smoke test (create a guest, save a pattern, load it back) runs in CI
- [ ] A Helm chart for any Kubernetes cluster, tested in CI, with `edge` (every passing merge) and `stable` (tagged releases) channels

## Guided onboarding with AI assistants

- [ ] Skills for running, testing, developing and deploying Crossly, written against scripts that CI exercises
- [ ] A skill that guides non-developers through contributing an embroidery pattern

## Public release

- [ ] First stable release
- [ ] A guest's patterns move with them when they sign in to an existing account
- [ ] Rate limiting, and cleanup of stale guest data and expired sessions
- [ ] Backups for stored patterns
- [ ] Telemetry is correlated across the editor and the services: one action of a person is one trace, and every log line of it carries the same trace ID
- [ ] Loading very large patterns (for example 1000 by 1000) no longer hangs

## The pattern model in the editor

Problems to fix when the editor is connected to the current patterns service.

- [x] The validator never checks the Y coordinates: it reads the X ones twice.
- [x] Threads with the same colour and width are saved as one, so the name of the second is lost.
- [ ] A pattern is not saved on its own, and a new one cannot be created: only `crosslySave()` in the browser console replaces a loaded one.
- [ ] Neither the editor nor the patterns service checks that a point is inside the fabric, or that a thread number exists.
- [ ] One validator for the pattern model. `DataModelValidator` lives in the contracts of the patterns service and that service already uses it; the editor adopts it from npm and drops its own copy of the rules and of the version constant.
- [ ] Later, the data model repository owns the model: its types, its version constant and its validator, as a package of their own, once a second service needs the model. The contracts of the patterns service then keep only the answers of its API and re-export the model, so no import changes.
- [ ] The data model specification catches up with the rules: the needle path starts at the back and alternates, how `columns`, `rows` and the half-step indexes work, that the X and Y lists have the same length, whether `threads` may be empty and whether `name` has a minimum length, and that the model's version changes only for a breaking change.

## After the first release

- [ ] Signing out everywhere

## Open questions

- Helm chart versus plain manifests for the packaging in S4 (Helm is the current preference)
- Whether to add a Bulgarian-language README
- How we notice that production is broken (alerts, an external probe)
