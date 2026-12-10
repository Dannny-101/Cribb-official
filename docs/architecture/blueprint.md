# Cribb Architecture Blueprint

- **Version:** 0.1 (draft)
- **Date:** 2026-12-10
- **Status:** Living document — structural changes require an ADR; elaboration
  and open-question resolution are edited in place.
- **Authority chain:** ADRs in `docs/decisions/` override anything here on
  conflict. This document explains the system the ADRs decided.

## 1. What the system is

Cribb is a multi-household home-management application (ADR-0005) built as a
**modular monolith on real infrastructure** (ADR-0002), deployed on a
**serverless free-tier mosaic with a portability spine** (ADR-0003), under a
strict $0 budget. Modules derive from prominent open-source software where
compatible donors exist (ADR-0004). Finance is built first and sets the
template (ADR-0006).

## 2. The stack layers

The system is a layered stack. Each layer may depend only on the layers below
it — never upward, never sideways inside the application core. This is the
structural rule that keeps the monolith modular.

```
┌─────────────────────────────────────────────────────────────┐
│ L4  INTERFACE      PWA UI · module screens · design system  │
├─────────────────────────────────────────────────────────────┤
│ L3  APPLICATION    use cases · module public APIs · events  │
├─────────────────────────────────────────────────────────────┤
│ L2  DOMAIN         entities · money · splits · ledger rules │
├─────────────────────────────────────────────────────────────┤
│ L1  INFRASTRUCTURE persistence adapters · storage · queues  │
├─────────────────────────────────────────────────────────────┤
│ L0  PLATFORM SERVICES — not our code, operated by vendors   │
│     edge compute · Postgres · object storage · telemetry    │
└─────────────────────────────────────────────────────────────┘
```

- **L4 Interface** — the mobile-first PWA. Renders module screens, owns no
  business logic. Talks to L3 only.
- **L3 Application** — use cases ("add expense", "complete chore") composed
  from domain rules and module public APIs. Owns transaction boundaries and
  emits domain events.
- **L2 Domain** — pure rules. No framework, no database imports, no I/O.
  Testable in isolation by construction. Money is integer minor units here —
  always, everywhere.
- **L1 Infrastructure** — adapters implementing the ports L2/L3 declare:
  Postgres repositories, object-storage clients, queue publishers. The only
  layer that knows vendor specifics; the portability spine (ADR-0003) is
  enforced here.
- **L0 Platform services** — consumed, not built: edge compute, serverless
  Postgres, object storage, telemetry. The reference-architecture functions
  these cover are mapped in §5.

## 3. The five modules

| Module | Owns | Must never do | Donor lineage (ADR-0004) |
|---|---|---|---|
| Home/Feed | household timeline, activity events, notifications surface | hold financial truth; judge what events mean | Custom |
| Finance | bills ledger, other-expenses ledger, splits, balances, settlements, repayments | net across the two ledgers; float arithmetic | Fork candidate: Spliit (MIT, verified 2026-12-10) |
| Chores | chore definitions, recurrence, assignment, completion, points | see nutrition targets or private member data | Reference-study: Grocy (license pending verification) |
| Diet | meals, meal plans, nutrition records, estimates honesty | guess calories — unknown is "estimate incomplete", never zero | Reference-study: Mealie / open food data |
| Inventory | shared & personal stock, quantities, consumption, restock states | money valuation of stock (that is Finance's) | Reference-study: Grocy |

Carried forward as hard domain rules from the prototypes (recorded in
AGENTS.md, restated here because they shape every module): integer-minor-unit
money only; the two finance ledgers never net across; consequential UI states
require confirmed results; unknown nutrition is explicitly incomplete, never
invented.

## 4. Module boundaries and communication

Per ADR-0002, inside the monolith:

1. Modules expose a **public interface** (types + use-case functions + events
   emitted). Everything else in the module is internal and unimportable.
2. Data ownership is physical: tables are namespaced `finance_*`, `chores_*`,
   etc.; no cross-module reads or writes. Shared identity data (users,
   households, memberships) is owned by a small **core kernel** — not a sixth
   module, but the tenancy and identity spine every module depends on (L2/L3).
3. Cross-module effects travel as **domain events** through one seam. In the
   monolith the seam is an in-process event bus with the same contract a queue
   would have — so when scale demands it, the bus is swapped for a real queue
   (L0 service) without touching module code. This is the extraction path,
   exercised from day one rather than promised.

## 5. Reference-architecture mapping (the honest version)

The microservice reference diagram is a diagram of **functions**, not of who
operates them. Mapping each function to this system:

| Reference function | In Cribb | Operated by |
|---|---|---|
| API gateway / edge routing | Cloudflare edge + application router | vendor (L0) |
| AuthN/AuthZ server | OPEN — see OQ-3; household-scoped authorization always enforced in L3 | pending |
| Service layer | the modular monolith: five bounded modules | us |
| Database + replication | serverless Postgres; replication is the vendor's problem | vendor (L0) |
| Distributed cache | **omitted by decision** (ADR-0002) — added later by ADR if ever needed | — |
| Distributed messaging | internal event seam now; queue service when extraction demands it | seam: us; future queue: vendor |
| Metrics + dashboards | OpenTelemetry → Grafana Cloud free tier (verified 2026-12-10: 10k series, 14-day retention) | vendor (L0) |
| Log aggregation | OTLP/structured logs → Grafana Cloud (50 GB free tier, verified 2026-12-10) | vendor (L0) |
| Service registry | **omitted by decision** — one deployable has nothing to register | — |

The showcase value is the judgment visible in this table — including the two
omissions — not the count of boxes.

## 6. Deployment shape

Per ADR-0003: Cloudflare (compute + static assets, free tier 100k req/day,
verified 2026-12-10) serving the PWA and application; Neon serverless Postgres
(free tier 1 GB/project, scale-to-zero, verified 2026-12-10); object storage
behind the S3-compatible port (exact vendor: OPEN); Grafana Cloud for
telemetry. Everything behind the portability spine: standard SQL, S3 API,
OTLP, owned interfaces for cache/queue semantics. The self-hosted swap map
(full Docker-Compose alternative stack) is documented as the exit plan in
`docs/runbooks/` once deployment exists — NOT ESTABLISHED yet.

## 7. Open questions registry

Open questions are first-class citizens: each has an owner and is resolved by
ADR. None block the foundation documents; OQ-1 and OQ-2 block code scaffold.

| ID | Question | Blocks | Notes |
|---|---|---|---|
| OQ-1 | Application framework for the Cloudflare target (e.g. Next.js-on-Workers vs. framework-light Workers app) | scaffold | Spliit donor is Next.js — pulls toward Next.js-on-Workers; 10 ms CPU ceiling and asset model need honest evaluation |
| OQ-2 | Data access layer (e.g. Drizzle vs. Prisma inherited from donor fork) | scaffold | donor uses Prisma; house standard undecided; runtime cost on serverless is the deciding factor |
| OQ-3 | Authentication/identity approach (library-auth vs. managed-free auth) and how household membership/PIN-style joining maps onto it | finance module | Neon offers managed auth in free tier (verified 2026-12-10); evaluate against OSS-library options |
| OQ-4 | Object storage vendor for receipts (S3-compatible free tier) | finance receipts feature | Cloudflare R2 has a free tier — verify exact allowance before committing |
| OQ-5 | Design system direction — continuity of the archived v1 design language vs. fresh system | UI/UX workstream | owned by the UI/UX workstream per owner decision 2026-12-10; archive materials live in `~/Liberait/_archive/cribb/cribb-vite-household` and `ui-lab/experiments/004-cribb` |
| OQ-6 | Event seam contract details (envelope, ordering, delivery semantics within the monolith) | second module | finance can emit before consumers exist; contract must be fixed before a consumer lands |

## 8. References

- ADRs 0000–0006 in `docs/decisions/`
- Archived prototypes (local disk): `~/Liberait/_archive/cribb/cribb-nextjs-billsplit`,
  `~/Liberait/_archive/cribb/cribb-vite-household` — the latter's
  `docs/FUNCTIONAL-BLUEPRINT.md` remains the richest domain-behavior reference
- ui-lab experiment (local disk): `~/Liberait/Idea and Cool Builds/ui-lab/experiments/004-cribb`
- Spliit donor: github.com/spliit-app/spliit (MIT — verified 2026-12-10)
