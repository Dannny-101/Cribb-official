# ADR-0001: Single public monorepo

- **Status:** Accepted
- **Date:** 2026-12-10
- **Deciders:** Danny (project owner)

## Context

The project needs a repository strategy and a visibility posture. Constraints:
strict $0 budget; the repository is a showcase artifact; the governance model
the project follows (one repo holding code + documentation + dev-environment
guide, with clear ownership) comes from the project's reference documents.

## Decision

One repository — `Cribb-official` — holds everything: application source,
infrastructure definitions, documentation, ADRs, and runbooks. The repository
is **public from early in its life**, before the product is finished.

Cost analysis, because the question was explicitly asked: polyrepo and
monorepo are identical in dollar cost (GitHub private and public repos are
both free, unlimited). The real cost of polyrepo is time — cross-repo
dependency coordination, duplicated CI, scattered documentation — and it only
pays off with multiple independent teams, which this project does not have.

## Consequences

- Positive: one versioned snapshot describes the whole system; atomic
  cross-module changes; the dev-environment story stays short.
- Positive: public visibility is the showcase; public repos also receive
  unlimited free CI minutes (verified 2026-12-10, GitHub pricing) vs 2000
  minutes/month for private — comfortable either way, but public removes the
  question.
- Positive: license compliance for any derived open-source work is satisfied
  by construction.
- Negative: everything in the repo is public — secret hygiene, attribution
  hygiene, and professional tone in commits are mandatory from the first
  commit, not retrofitted.
- Negative: visibility before polish is uncomfortable. Accepted deliberately.

## Alternatives considered

- **Polyrepo** — rejected: no dollar saving, real time cost, no independent
  teams to justify it.
- **Private until presentable** — rejected by owner: the exemplar's formation
  process is itself part of the showcase.
