# Cribb

**Cribb is a multi-household home-management app: shared finance, chores, diet,
inventory, and a household feed — built mobile-first, self-hosted-friendly, and
engineered as a reference example of how we build software.**

This repository is deliberately two things at once:

1. **The product** — the Cribb app itself.
2. **The exemplar** — the documentation, decision records, structure, and work
   discipline in this repo are maintained as a reusable template for future
   projects. Every significant decision is recorded; every claim in the docs is
   either verified-with-a-date or honestly marked as open.

## Modules

| Module | Responsibility |
|---|---|
| Home/Feed | Household timeline, activity, notifications — the glue |
| Finance | Bills and other-expense ledgers, splits, balances, settlements |
| Chores | Recurring and ad-hoc household tasks, assignment, points |
| Diet | Meals, nutrition tracking, meal planning |
| Inventory | Shared and personal stock, consumption, restocking |

## Repository map

- `docs/decisions/` — Architecture Decision Records (ADRs). Read these first.
- `docs/architecture/` — the system blueprint: layers, module map, platform services.
- `docs/workstreams/` — parallel workstream definitions and their gates.
- `docs/runbooks/` — how to run, deploy, and operate. Includes the dev-environment guide.
- `docs/` README — how the documentation system itself works.

Application source does not exist yet — the project is in its foundation phase.
See `docs/architecture/blueprint.md` for what will be built and in what order.

## Development environment

**NOT ESTABLISHED.** The dev-environment guide will live in
`docs/runbooks/dev-environment.md` once the scaffold lands. A reproducible,
documented setup is a hard requirement of this project, not an afterthought.

## License and attribution

This project is open source under the MIT license — see `LICENSE`.

Cribb studies, and in places derives from, prominent open-source software.
Every reuse — forked code, adapted design, or borrowed domain model — is
attributed in `docs/decisions/0004-module-origin-policy.md` and in the
affected module's own documentation. Licenses of donor projects are respected
and their LICENSE files travel with any derived code.
