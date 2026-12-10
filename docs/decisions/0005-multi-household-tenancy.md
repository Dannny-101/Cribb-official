# ADR-0005: Multi-household tenancy from day one

- **Status:** Accepted
- **Date:** 2026-12-10
- **Deciders:** Danny (project owner)

## Context

Both predecessor prototypes modeled exactly one household (a three-person
home, members joining by shared code/PIN). Cribb is intended to scale beyond
one household, and tenancy is one of the most expensive things to retrofit:
every table, every query, every authorization check, and every cached object
is affected.

## Decision

**Household is a first-class tenant entity from the first schema.**

- Every household-scoped row carries a household reference; there are no
  implicitly-global domain tables.
- Users can belong to households through a membership entity with a role,
  so the model does not collapse if one person ever joins two households.
- Authorization is always evaluated in household context: a user may act on
  data of a household they belong to, and never outside it.
- The fact that, in practice, one household will use this for a long time is
  irrelevant to the model — tenancy is cheap at design time and ruinous as a
  retrofit.

## Consequences

- Positive: the scale-later story is real in the data layer, not just in
  diagrams; the exemplar shows correct multi-tenant hygiene from commit one.
- Positive: authorization bugs — the worst kind for a finance-bearing app —
  are structurally harder to write.
- Negative: every query carries tenancy scoping; slight complexity cost in
  data access, accepted. Test suites must include cross-household isolation
  tests as a standing requirement.

## Alternatives considered

- **Single household (as in both prototypes)** — rejected: the migration path
  from implicit single-tenancy to multi-tenancy is precisely the kind of
  rewrite this project exists to avoid demonstrating.
