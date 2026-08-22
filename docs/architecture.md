# Architecture Foundation

## Guiding shape

Separate time-accounting rules from delivery and vendor concerns:

- **Presentation:** timer, entry editor, period review, and export flows.
- **Application:** commands, queries, authorization, approval, and orchestration.
- **Domain:** clients, projects, entries, timers, periods, and audit events.
- **Infrastructure:** persistence, identity, notifications, calendars, and
  export integrations.

Begin as a modular monolith unless measured needs justify additional services.
Domain calculations must be testable without the UI or wall clock.

## Core concepts

- **Client:** an optional business context containing projects.
- **Project:** the primary target to which time is attributed.
- **Time entry:** a start instant, end instant, duration, attribution, status,
  and notes.
- **Timer:** transient state that produces an entry when stopped.
- **Period:** a configured reporting interval with open, submitted, or locked
  state.
- **Audit event:** an attributable record of a material lifecycle change.

## Invariants

- At most one timer is active for a user unless the product explicitly changes.
- An entry's end follows its start and duration is non-negative.
- Instants have unambiguous time-zone representation.
- Locked entries cannot change without an explicit correction and audit event.
- Totals use a documented interval and rounding policy.
- Archived projects retain historical entry references.
- Every record is scoped to an authorized principal.

## Decisions to make before implementation

Document the application stack, identity model, persistence layer, instant and
time-zone representation, week boundary, rounding policy, lock and correction
workflow, audit retention, export formats, integration boundaries, and
deployment target. Store major choices under `docs/decisions/`.
