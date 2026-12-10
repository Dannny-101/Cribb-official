# ADR-0000: Use Architecture Decision Records

- **Status:** Accepted
- **Date:** 2026-12-10
- **Deciders:** Danny (project owner)

## Context

Cribb is an exemplar project: its documentation and decision trail are
deliverables in themselves, intended to be reused as a template by future
projects. Two predecessor prototypes (`cribb-nextjs-billsplit`,
`cribb-vite-household`, now archived) left useful domain knowledge but no
decision trail — their reasoning is unrecoverable, which is part of why their
value was hard to carry forward.

## Decision

Every architecturally significant decision is recorded as a numbered ADR in
`docs/decisions/` using the format demonstrated by this record: Status, Date,
Deciders, Context, Decision, Consequences, Alternatives considered.

ADRs are immutable once Accepted. Change happens by superseding, never by
editing. The process rules are defined in `docs/README.md`.

## Consequences

- Positive: the reasoning behind every fork in the road survives; future
  projects can copy not just the answers but the way answers were reached.
- Positive: review becomes concrete — a gate can point at an ADR.
- Negative: writing is slower than not writing. Accepted as the explicit cost
  of the exemplar goal.

## Alternatives considered

- **Wiki / external docs tool** — rejected: documentation must live in the
  repo beside the code, versioned with it, or it drifts and dies.
- **No formal records** — rejected: demonstrated failure mode of both
  predecessor prototypes.
