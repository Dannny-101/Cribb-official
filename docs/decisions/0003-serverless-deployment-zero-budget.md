# ADR-0003: Serverless free-tier deployment with a portability spine

- **Status:** Accepted
- **Date:** 2026-12-10
- **Deciders:** Danny (project owner)

## Context

The project has a strict $0 budget. The architecture (ADR-0002) needs real
infrastructure: compute, database, object storage, messaging, observability.
Two coherent $0 paths exist: self-hosting the open-source infrastructure zoo
on a free VM (Oracle Cloud always-free ARM, or spare hardware behind a tunnel),
or consuming serverless free tiers.

Verified foundation facts (verified 2026-12-10, vendor documentation):

| Service | Free allowance |
|---|---|
| Cloudflare Workers | 100,000 requests/day; 10 ms CPU per invocation; static assets free and unlimited |
| Neon Postgres | Permanent free plan, no card: 1 GB storage per project, 100 CU-hours compute/month, scales to zero when idle, 10 branches |
| Grafana Cloud | Permanent free tier, no card: 10k active metrics series, 50 GB logs, 14-day retention |

These suffice for a household app by an order of magnitude.

## Decision

Deploy on the serverless free-tier mosaic: **Cloudflare for compute and edge
delivery, Neon for Postgres, Grafana Cloud for observability.** Total cost
target: $0, with free-tier limits treated as engineering constraints that are
documented, not discovered in production.

**The portability spine.** Every external dependency is accessed only through
a standard, widely-implemented interface:

- Database: plain Postgres wire protocol and standard SQL — no
  vendor-exclusive features without an ADR recording the lock-in accepted.
- Object storage: S3-compatible API.
- Telemetry: OpenTelemetry (OTLP).
- Cache/queue semantics: behind small internal interfaces owned by us.

The deployment target is therefore a replaceable detail. Each service's
self-hosted or alternative-cloud swap is documented in the blueprint, so
"scale later" — including migrating off free tiers or off serverless entirely —
is a planned operation rather than a rewrite. Free-tier rug-pulls are a known
vendor risk; portability is the mitigation.

Two constraints shape design from day one and are accepted knowingly:

1. The 10 ms CPU-per-invocation ceiling means no heavy computation inside a
   request lifecycle — heavy work is deferred, batched, or precomputed.
2. Scale-to-zero means cold starts exist; the UI tolerates them honestly.

## Consequences

- Positive: near-zero operational burden — no patching, no 2am oncall for a
  household app; the project's scarce resource (owner time) goes to the domain.
- Positive: genuinely $0 today, and the cost curve is continuous rather than a
  cliff when usage grows.
- Negative: the showcase demonstrates *consuming* infrastructure well rather
  than *operating* it. Compensated: the portability documentation includes the
  full self-hosted mapping, so both stories exist in the docs.
- Negative: free-tier ceilings are real (100k requests/day, 1 GB storage).
  Accepted as design constraints; hitting them is a success scenario with a
  documented next step.

## Alternatives considered

- **Self-hosted VM path (Oracle always-free ARM / spare hardware + tunnel)** —
  rejected: maximum fidelity to the operate-it-yourself story, but instance
  reclamation risk, capacity roulette, and full ops burden fall on the owner.
  Recorded as the documented swap target in the portability spine, so the
  knowledge is not lost.
- **Cloud-managed paid services** — rejected: violates the $0 constraint.
