# Stream processor integration tests — testing notes

> December 2026 documentation note #079 for **AI Traffic Control**, dated 2026-12-04.
> Part of the December 2026 documentation improvement series (docs-only; no code changes).

## Overview

This note collects the practical testing notes for the stream processor integration tests area of
AI Traffic Control. The primary file for this area is `tests/integration/test_stream_processor.py`; start there, then follow
its imports/exports to the surrounding modules listed under "Related files".

Keeping this information in the repository (rather than in chat or a ticket)
means a new contributor can work through it without asking for tribal knowledge.

## What to check

- Identify the existing automated tests that already cover this area.
- Note the manual happy-path steps a reviewer can run in a few minutes.
- List edge cases worth adding a test for next (empty, large, and invalid input).
- Record how to run just this area's tests without running the full suite.
- Note any fixtures or seed data the tests depend on.

## Related files

- `tests/integration/test_stream_processor.py` — primary implementation for this area
- `README.md` — project overview, setup, and scripts
- `CHANGELOG.md` — what changed, per release/PR series
- `docs/dec-2026-notes/` — the rest of this December 2026 documentation series

## Suggested follow-ups

- If any step above no longer matches the code, open a small docs PR to correct it.
- If a check fails repeatedly, convert it into an automated test or CI check.
- Link this note from any runbook or issue that touches this area.

## Companion checklist

See the [companion checklist](079-stream-processor-integration-tests-testing-notes-checklist.md) for the tick-box version of "What to check".
