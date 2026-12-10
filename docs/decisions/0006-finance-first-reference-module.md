# ADR-0006: Finance is the first module and the reference implementation

- **Status:** Accepted
- **Date:** 2026-12-10
- **Deciders:** Danny (project owner)

## Context

Modules will be built one at a time, but whichever is built first becomes the
template the other four copy: project structure, testing approach, error
handling, API conventions, event usage, documentation format. Choosing the
first module is therefore choosing the exemplar-of-the-exemplar.

## Decision

**Finance is built first.** Rationale:

1. It has the richest domain of the five modules — integer-minor-unit money,
   two strictly separated ledgers (bills vs. other expenses), uneven splits,
   balances, settlements — so the template it establishes covers the hardest
   cases rather than being retrofitted when a harder module arrives.
2. It has the strongest donor candidate (Spliit — MIT, TypeScript/Next.js,
   verified 2026-12-10; see ADR-0004), exercising the module-origin policy end
   to end on its first use: license review, fork evaluation, adaptation notes.
3. It is the historical heart of the product across both prototypes, so the
   most prior thinking exists for it (archived prototypes, functional
   blueprint) — reference material is richest where the risk is highest.

The finance module must establish, as template for all later modules:

- module directory structure and public-interface conventions
- domain/application/infrastructure layering inside a module
- testing structure: unit tests for domain rules, isolation tests for tenancy
- error and confirmation semantics for consequential actions
- domain-event emission for cross-module effects
- its own documentation: purpose, data model, donor attribution, decisions

## Consequences

- Positive: the hardest domain shapes the template; later modules are simpler
  instances of an already-proven pattern.
- Positive: the module-origin policy gets a full real exercise immediately,
  producing the reference example of compliant OSS derivation.
- Negative: hardest-first is slower to first visible product than picking a
  simple module. Accepted deliberately — the template quality matters more
  than early screenshots.

## Alternatives considered

- **Home/Feed first** — rejected: thinnest domain; as template it would
  under-specify everything that matters (money rules, ledger separation,
  settlement flows) and guarantee a painful retrofit.
- **Chores or Inventory first** — rejected: medium complexity; still forces
  template retrofitting when finance arrives.
