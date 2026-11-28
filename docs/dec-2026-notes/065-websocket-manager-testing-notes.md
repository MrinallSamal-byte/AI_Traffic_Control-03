# WebSocket manager — testing notes

> December 2026 documentation note #065 for **AI Traffic Control**, dated 2026-11-28.
> Part of the December 2026 documentation improvement series (docs-only; no code changes).

## Overview

This note collects the practical testing notes for the websocket manager area of
AI Traffic Control. The primary file for this area is `api_server/websocket_manager.py`; start there, then follow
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

- `api_server/websocket_manager.py` — primary implementation for this area
- `README.md` — project overview, setup, and scripts
- `CHANGELOG.md` — what changed, per release/PR series
- `docs/dec-2026-notes/` — the rest of this December 2026 documentation series

## Suggested follow-ups

- If any step above no longer matches the code, open a small docs PR to correct it.
- If a check fails repeatedly, convert it into an automated test or CI check.
- Link this note from any runbook or issue that touches this area.

## Companion checklist

See the [companion checklist](065-websocket-manager-testing-notes-checklist.md) for the tick-box version of "What to check".
