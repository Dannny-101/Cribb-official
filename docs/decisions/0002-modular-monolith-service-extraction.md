# ADR-0002: Hybrid architecture — modular monolith core on real infrastructure

- **Status:** Accepted
- **Date:** 2026-12-10
- **Deciders:** Danny (project owner)

## Context

The project's reference architecture (a classic microservice diagram: API
gateway, service registry, independent services, distributed cache, messaging,
observability) is designed for organizations with many teams and heavy
traffic. Cribb has neither. But it is explicitly intended to scale later, and
its architecture is a showcase. The question: how literally to copy the
reference.

## Decision

**One application — a modular monolith — running on real, prominent,
off-the-shelf infrastructure services.**

The five modules (Home/Feed, Finance, Chores, Diet, Inventory) live inside one
deployable application, each as a bounded module with strict rules:

1. A module never imports another module's internals. Cross-module
   communication uses only the interfaces each module explicitly exports.
2. Each module owns its data. Tables are namespaced per module; no module
   reads or writes another module's tables.
3. Cross-module effects (e.g. "a completed chore posts to the feed") travel
   through domain events over a defined seam — in-process today, a real queue
   later — so the seam is exercised from day one.

Because boundaries and seams are real, any module can later be extracted into
a standalone service **without rethinking the system** — extraction is a
deployment operation, not a redesign. That extraction path is documented in
the blueprint and is the project's honest answer to "will it scale".

The surrounding infrastructure (gateway, auth, database, observability) is
off-the-shelf software or services — we do not write our own versions of
commodity infrastructure. What we write ourselves is the domain: the modules.

Elements of the reference diagram that do not serve a system of this scale —
service registry, distributed cache, per-service databases — are deliberately
omitted **by decision, not by ignorance**. If a future need arises, each is
added through its own ADR.

## Consequences

- Positive: one deployable, one test database, one dev process — the
  day-to-day weight that killed both predecessor prototypes is minimized.
- Positive: the showcase demonstrates judgment (knowing what *not* to build)
  rather than cargo-culting a diagram — which is the more valuable exemplar.
- Negative: "microservices" is absent from the résumé line. Accepted; the
  extraction-path documentation compensates with substance.
- Negative: module boundaries inside one codebase require discipline that
  microservices enforce physically. Mitigated by boundary rules being
  lint-enforceable and gate-checked (mechanism: OPEN, decided in scaffold).

## Alternatives considered

- **Full microservices from day one** — rejected: 2–3x operational cost in
  time and complexity at zero user benefit at this scale; ceremony without
  substance.
- **Macro-services (2–4 coarse services)** — rejected: the splitting line it
  drew (finance isolated for money-safety) is already enforced inside the
  monolith by ledger separation; network boundaries would add failure modes
  without adding safety.
