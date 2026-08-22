# Timesheet Tracker

A straightforward time-tracking demo for recording work against clients and
projects, reviewing totals, and exporting trustworthy timesheets.

This repository is at the foundation stage. The product boundaries and core
time-accounting rules are documented, but no application stack is selected.

## Product direction

The first useful version should let a person:

- manage clients, projects, and optional task labels;
- record time with a running timer or manual entry;
- add notes and mark time as billable or non-billable;
- review daily, weekly, client, and project totals;
- detect overlaps and incomplete entries; and
- submit or lock a period and export a timesheet.

The initial product tracks and reports time. Payroll calculation, invoicing,
employee surveillance, and autonomous edits are outside its scope.

## Repository status

**Foundation stage.** Time-zone rules, approval workflow, export contracts, and
the technology stack require explicit decisions before feature work.

## Documentation

- [Product brief](docs/product.md)
- [Architecture](docs/architecture.md)
- [Development guide](docs/development.md)
- [Agent instructions](AGENTS.md)

## Getting started

There are no setup, build, test, or run commands yet. Add reproducible commands
here when the initial project skeleton is introduced.

## Contributing

Make duration and time-zone behavior explicit, preserve an audit trail for
material edits, use synthetic records in tests, and update documentation with
behavior changes.
