# Cribb documentation

This documentation is a deliverable of the project, not a byproduct. It is
maintained so that a newcomer — or a future project copying this structure —
can understand **what** the system is, **why** it is that way, and **how** to
work on it, without asking anyone.

## Layout

| Directory | Contents |
|---|---|
| `decisions/` | Architecture Decision Records (ADRs), numbered, immutable |
| `architecture/` | The system blueprint and supporting architecture documents |
| `workstreams/` | Parallel workstream definitions, ownership, and gate criteria |
| `runbooks/` | Operational guides: dev environment, deployment, incidents |

## Decision records

ADRs follow a simple lifecycle:

- **Proposed** → under discussion, not yet binding
- **Accepted** → binding. Contradicting an accepted ADR in code or behavior is
  a defect, full stop.
- **Superseded** → replaced by a newer ADR. Never edited after acceptance,
  never deleted — the history of why-we-changed-our-mind is part of the value.

An ADR is required before: adopting or removing a dependency or service,
choosing a technology for a layer, changing a module boundary, anything that
costs money, and anything future-contributors would otherwise have to reverse
-engineer from code.

## Writing standard

1. Facts are **verified and dated** (`verified YYYY-MM-DD`) or marked **OPEN**
   with an owner and a needed-by. Nothing in between — no plausible-sounding
   guesses presented as fact.
2. Alternatives are always recorded with the honest reason they were rejected.
3. Short. A decision record that needs a chapter to justify itself is usually
   hiding a bad decision.
