# Lane: Platform

- **Status:** defined, not started
- **Updated:** 2026-12-10

## Purpose

Everything that makes the software run somewhere: the reproducible dev
environment, deployment to the free-tier mosaic (ADR-0003), CI/CD,
observability wiring, infrastructure-as-code, and all operational runbooks.
The dev-environment guide is this lane's first deliverable debt — the repo
currently carries an explicit NOT ESTABLISHED marker for it.

## Owns paths

- `infra/`, `wrangler*` / deployment configuration (once they exist)
- `.github/` — CI/CD workflows
- `docs/runbooks/`
- root-level tooling configuration (package manager setup, lint/typecheck
  wiring — jointly with Core where it touches `src/`)

## Does not own

- Application code and domain logic (Core).
- Visual design decisions (UI/UX) — though Platform serves asset-delivery
  needs UI/UX raises.

## Gates

- **G-P1 — toolchain approved** before scaffold: package manager, Node/runtime
  versions, framework resolution of OQ-1/OQ-2 (joint with Core), recorded as
  ADRs.
- **G-P2 — dev environment reproducible** before module implementation begins:
  a fresh machine (or fresh session) can reach a running app using only
  `docs/runbooks/dev-environment.md`. Verified honestly or marked NOT
  ESTABLISHED.
- **G-P3 — deployment pipeline approved** before first deploy; deploys only
  free-tier resources, verified against the $0 constraint with dated facts.
- **G-P4 — observability baseline approved** before anything is called
  "live": telemetry flowing to Grafana Cloud free tier, documented limits.

## Current status

Not started. First job is co-resolving OQ-1/OQ-2 with Core, then scaffold +
dev environment.

## Next actions

1. Evaluate OQ-1 candidates honestly against the 10 ms CPU ceiling and free
   tier limits (vinext/Next.js-on-Workers vs. lighter Workers-native setup;
   note the donor pull toward Next.js).
2. Same for OQ-2 (Prisma-inherited vs. Drizzle) with serverless driver
   reality as the deciding factor.
3. Draft scaffold + dev-environment runbook toward G-P2.

## Blockers

- OQ-1, OQ-2 open (jointly owned with Core).
