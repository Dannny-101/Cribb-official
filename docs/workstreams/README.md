# Workstreams — parallel work system

- **Version:** 0.1 (proposed — pending owner approval)
- **Date:** 2026-12-10

Work on Cribb is segmented into **lanes**. Each lane owns a concern, a set of
paths, and its gates. The system is built to run in two modes, interchangeably:

- **Concurrent mode** — multiple independent agent sessions, each working one
  lane at the same time.
- **Single-session mode** — one session alternating between lanes.

Both modes obey the same rules, because the unit of coordination is the lane,
not the session.

## The lanes

| Lane | Owns | Definition file |
|---|---|---|
| **Core** | kernel (identity, tenancy), module domains, application layer, data access, tests of the above | `ws-core.md` |
| **UI/UX** | design system, screens, interface components, PWA experience, design decisions (OQ-5) | `ws-ui-ux.md` |
| **Platform** | deployment, infrastructure, CI/CD, dev environment, observability, runbooks | `ws-platform.md` |

Documentation and governance are **cross-cutting**, not a lane: every lane
writes its own docs and ADRs as part of its definition of done. The project
owner owns governance — gate approvals, ADR acceptance, arbitration between
lanes.

## Lane files are self-describing

Each lane file carries: purpose, owned paths, gate criteria, **current status**,
next actions, and blockers. Any session — in either mode — cold-starts a lane
by reading: `AGENTS.md` → relevant ADRs → the blueprint → the lane file. A lane
file that doesn't reflect reality is a defect; updating it is part of finishing
any work unit.

## Concurrency protocol

1. **Path ownership is the collision avoidance system.** A lane never writes
   outside its owned paths. Shared paths are exactly two: `docs/decisions/`
   and `docs/architecture/blueprint.md` — rules below.
2. **ADR numbering under concurrency:** pull before writing an ADR; claim the
   next number by pushing promptly. On collision, the ADR that lands second is
   renumbered by its author before merge. Numbers are never reused.
3. **Blueprint edits** are small and section-scoped. Structural change to the
   blueprint is itself gated (owner approval) regardless of lane.
4. **Trunk-based flow:** small, complete, honestly-labeled commits on short
   branches or directly on main; integrate early and often. Large long-lived
   divergence is how the predecessors died.
5. **Cross-lane needs are events, not intrusions.** If Core needs something
   from Platform (a queue, a bucket), it files a request in the owning lane's
   file (blockers section) rather than building it. Lanes serve each other
   through requests, never by writing in each other's paths.
6. **Gates are synchronous with the owner.** No lane crosses a gate without
   explicit owner approval, regardless of mode. Approval is recorded in the
   lane file with a date.

## Universal gates (all lanes)

- **G-cost:** anything that could incur cost — ADR first, always. ($0 budget.)
- **G-license:** any OSS derivation — license verified and recorded first (ADR-0004).
- **G-docs:** no work unit is done without its docs: ADRs for decisions,
  lane-file status update, runbook if operations-relevant.
- **G-truth:** verification reported as PASS / FAIL / NOT ESTABLISHED.
