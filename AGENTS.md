# Cribb — agent rules

Read `README.md`, then `docs/decisions/` (in number order), then
`docs/architecture/blueprint.md` before doing any work. Those documents are
the authority; this file is the short procedural version.

## Process rules

- **Docs-first.** No significant decision is implemented before it is recorded
  as an ADR and accepted. If work reveals that an ADR was wrong, write a new
  ADR that supersedes it — never edit history.
- **Honesty in verification.** Report checks as PASS, FAIL, or NOT ESTABLISHED.
  Never claim something works because it should. Facts written into docs carry
  a verification date or are marked OPEN.
- **Gates are real.** Each workstream defines gate criteria in
  `docs/workstreams/`. Work does not cross a gate without explicit approval
  from the project owner.
- **Module boundaries are law.** Modules communicate only through the seams
  defined in the blueprint. No cross-module imports of internals, ever — even
  when it would be faster.
- Do not commit or push unless explicitly asked.

## Domain rules carried forward from the prototypes

- Money is always integer minor units (MYR sen). Never floats.
- Consequential UI states require confirmed results — no optimistic fiction.
  Demo or unverified states are labeled honestly.
- Bills and other-expenses are separate ledgers; netting never crosses ledgers.

## Environment and safety

- Strict $0 budget. Any dependency, service, or tool that could incur cost
  requires an ADR before adoption.
- Never commit secrets. `.env.example` placeholders only.
- This repo is public. Everything written here — code, docs, commit messages —
  is written for a public audience.
