# ADR-0004: Module origin policy — fork compatible donors, reference the rest

- **Status:** Accepted
- **Date:** 2026-12-10
- **Deciders:** Danny (project owner)

## Context

A standing project directive: build less of our own code — prominent
open-source software already solved many of these domains, and time is the
scarcest resource. The owner's stated preference is **fork-and-modify**:
derive from OSS codebases rather than write from scratch.

That preference collides with the deployment reality (ADR-0003): a fork only
survives on serverless infrastructure if the donor is already in a compatible
runtime (TypeScript/JavaScript). The most prominent household OSS applications
are not: Grocy is PHP, Firefly III is PHP/Laravel, Mealie is Python — none can
run in the target environment regardless of modification effort.

## Decision

Module origins are decided **per module, by donor compatibility**, with
fork-and-modify as the preferred mode wherever it is genuinely available:

1. **Fork-and-modify** — preferred when a prominent donor exists in a
   compatible stack. The fork keeps the donor's LICENSE file and attribution
   chain intact; the derivation is documented in the module's docs.
2. **Reference-and-rebuild** — the fallback when the best donor is in an
   incompatible stack: study the donor's data model, feature set, and flows;
   implement cleanly in our own stack; credit the donor explicitly.
3. **Custom** — where no meaningful donor exists (true for much of Home/Feed,
   the household glue), the module is ours entirely, and that is fine: the
   domain is the product.

**License review is a hard gate per module.** Before any derivation begins,
the donor's license is verified from the donor repository and recorded in the
module's own decision note. Any copyleft donor (AGPL/GPL) imposes license
terms on the derivative — adopting one requires an explicit decision, not
discovery after the fact. MIT/BSD/Apache donors require attribution, which we
give conspicuously regardless of license, because this repository models good
open-source citizenship.

**Facts are verified, never assumed.** Stack and license claims about donors
are checked against the donor repository and dated before being written into
any document.

Current donor landscape (verified 2026-12-10 unless noted):

| Module | Candidate donor(s) | License | Stack | Mode |
|---|---|---|---|---|
| Finance | Spliit (spliit-app/spliit, ~3.1k stars, active) | MIT (verified) | Next.js, TypeScript, Tailwind, shadcn/UI, Prisma, PostgreSQL | Fork-and-modify candidate — evaluation in finance module docs |
| Inventory, Chores, Diet | Grocy | license pending verification | PHP — incompatible runtime | Reference-and-rebuild (domain model study) |
| Diet | Mealie, open food-data sources | pending verification | Python — incompatible | Reference-and-rebuild / data sources only |
| Home/Feed | none meaningful | — | — | Custom |

## Consequences

- Positive: domain-modeling labor performed by mature projects is captured at
  a fraction of the cost; derivations start from working feature sets.
- Positive: the exemplar demonstrates correct open-source reuse — attribution,
  license compliance, honest derivation — which is itself showcase material.
- Negative: forked code imports the donor's conventions and dependencies
  (e.g. Spliit uses Prisma), which may conflict with house standards;
  reconciliation decisions are recorded per module.
- Negative: a repository containing large portions of others' code is a weaker
  demonstration of original work. Mitigated by genuine adaptation and by the
  custom modules being unmistakably ours.

## Alternatives considered

- **Strict fork-everything, including incompatible donors** — rejected:
  porting a PHP application to TypeScript serverless is a rewrite carrying the
  donor's conceptual baggage and license duties with none of the reuse value.
- **Reference-and-rebuild as default for everything** — rejected by owner,
  though noted: where no quality donor exists this is the mode anyway.
- **Run unmodified OSS apps as services behind our UX** — rejected under
  ADR-0003: PHP/Python services cannot run on the serverless target; running
  them would drag the project back to self-hosted infrastructure.
