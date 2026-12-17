# Lane: Core

- **Status:** defined, not started
- **Updated:** 2026-12-10

## Purpose

The application core: the kernel (identity, households, membership), the five
module domains, the application layer, data access, and the event seam. This
lane implements ADR-0002's boundaries and ADR-0005's tenancy in actual code.

## Owns paths

- `src/` (all of it, once it exists)
- `test/`, `tests/`
- `drizzle/` or equivalent migration/data-access directories
- module documentation under `docs/modules/`

## Does not own

- Anything visual or design-system-level (UI/UX lane) — Core exposes data and
  use cases; it does not decide how they look.
- Deployment, CI, infrastructure definitions (Platform lane).

## Gates

- **G-C1 — kernel spec approved** before kernel implementation: tenancy model,
  membership, identity lifecycle documented in `docs/modules/kernel.md`.
- **G-C2 — module spec approved** before each module implementation; Finance
  first (ADR-0006). Spec includes donor evaluation per ADR-0004: license
  verified, fork-vs-reference decision recorded.
- **G-C3 — reference implementation review**: the finance module, when first
  complete, is reviewed as the template before any second module starts.

## Current status

Blocked on OQ-1 (framework) and OQ-2 (data access layer) — resolution is
jointly owned with the Platform lane since both are deployment-sensitive.

## Next actions

1. Resolve OQ-1/OQ-2 (with Platform), record as ADRs.
2. Write kernel spec (G-C1).
3. Evaluate Spliit donor in depth (license already verified MIT 2026-12-10;
   evaluate data model vs. two-ledger requirement — note: Spliit has ONE
   ledger per group, Cribb requires TWO strictly separated ledgers; this
   adaptation is the heart of the finance derivation).

## Blockers

- OQ-1, OQ-2 open.
