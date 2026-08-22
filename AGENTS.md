# Repository Agent Instructions

## Purpose and status

Build a reliable personal timesheet tracker with clear project attribution and
exportable records. The repository is in its foundation stage; document a stack
or architectural decision before depending on it.

## Before changing code

- Read `README.md` and the relevant files under `docs/`.
- Inspect the tree, Git status, and actual project commands.
- Preserve unrelated user work and established conventions.
- Surface decisions that change time accounting, approval semantics, privacy,
  data retention, integrations, or operating complexity.

## Product rules

- Store instants unambiguously and display them in an explicit time zone.
- Define duration from authoritative timestamps; handle manual duration entries
  intentionally.
- Detect overlapping, negative, and implausible entries without silently
  rewriting them.
- Preserve an audit trail for edits to submitted or locked periods.
- Do not position the product as payroll, invoicing, or employee surveillance.
- Use synthetic clients, projects, identities, and time records in examples.

## Engineering rules

- Keep time and approval logic separate from UI, persistence, and integrations.
- Make rounding, week boundaries, and daylight-saving behavior deterministic.
- Enforce authorization and lock rules outside the client.
- Prefer reversible migrations and idempotent exports.
- Test changed calculations, lifecycle transitions, permissions, and failures.
- Update commands and docs whenever implementation behavior changes.

## Validation and completion

Run the repository's actual formatter, static checks, tests, and relevant manual
flows once available. Report exact evidence and remaining risks. A change is not
complete if totals are ambiguous, locked records can change without trace, or
time-zone edge cases are ignored.
