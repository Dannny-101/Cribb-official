# Lane: UI/UX

- **Status:** defined, not started
- **Updated:** 2026-12-10

## Purpose

Everything the user sees and touches: the design system, module screens,
navigation, PWA experience, motion and interaction quality. Owns OQ-5 — the
design-direction decision (continuity of the archived v1 design language vs.
fresh system), which the owner explicitly delegated to this lane.

## Owns paths

- `design/` — design explorations, mockups, assets-in-progress
- `docs/design/` — design system documentation, decisions, rationale
- Interface/component layer of the app once it exists (exact paths set at
  scaffold time; the boundary line: UI/UX owns rendering and interaction,
  Core owns data and use cases)

## Does not own

- Business logic, data models, API shapes (Core) — though UI/UX *requests*
  what it needs from Core through the lane-request mechanism.
- Deployment and assets pipeline configuration (Platform).

## Gates

- **G-U1 — design direction approved** (resolves OQ-5) before any screen
  implementation: continuity vs. fresh, decided with the archive materials
  reviewed (`~/Liberait/_archive/cribb/cribb-vite-household`,
  `ui-lab/experiments/004-cribb`).
- **G-U2 — design system foundations approved** before module screens: tokens,
  type, color, primitives, motion principles, accessibility floor (44px
  targets, honest-state labeling per project rules).
- **G-U3 — first module screen-flow approved** before implementation, using
  Finance as the first surface (aligned with ADR-0006).

## Current status

Toolchain installed (2026-12-17): three open agent-skill packages are
available to all sessions machine-wide — tasteskill 2.5.1
(`design-taste-frontend`, MIT), emilkowalski/skills (21 skills incl.
`apple-design`, `gestures`, `mobile-native`; MIT), impeccable v4.13.16
(Apache 2.0, official Devin harness). Provenance, licenses, and update
procedure: `~/Tooling/ui-skills/README.md`. These inform G-U1/G-U2 work
but are dev tooling, not shipped product code — no ADR-0004 derivation
gate applies to using them.

Can begin **immediately in parallel** — G-U1 work (design direction) does
not depend on OQ-1/OQ-2 or the scaffold. This is the lane best positioned
for concurrent-mode work right now.

## Next actions

1. Review archive design materials; draft design-direction proposal for G-U1.
2. Define evaluation criteria: mobile-first, one-primary-action-per-screen,
   honest-state labeling — carried from project rules.

## Blockers

None for G-U1. Screen implementation blocked on Core/Platform scaffold later.
