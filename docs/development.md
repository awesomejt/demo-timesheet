# Development Guide

## Current stage

No runtime stack is selected. Evaluate technology against deterministic clock
handling, accessibility, reliable persistence, export portability, and easy
testing with a controllable clock.

## Expected workflow

1. Start with a user-visible requirement and concrete time examples.
2. Specify instants, display time zones, intervals, rounding, and lifecycle
   transitions.
3. Implement a focused vertical slice with an injected clock.
4. Add unit tests for time math and integration tests for boundaries.
5. Run static, automated, and focused manual checks.
6. Update documentation and decision records.

## Baseline quality gates

Once code exists, document commands for setup, formatting, linting, type or
static checks, unit tests, integration tests, and local run. CI must use a fixed
clock and synthetic data rather than production integrations.

## Test coverage priorities

Cover zero and long durations, overnight work, time-zone changes,
daylight-saving gaps and folds, overlapping entries, active-timer recovery,
project archival, week boundaries, rounding, lock/correction flows,
authorization, and export reconciliation.

## Definition of done

Time semantics are explicit, calculations and lock rules are tested, errors and
recovery are usable, relevant checks pass, migrations preserve historical
records, and the documentation matches shipped behavior.
