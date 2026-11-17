# ML inference unit tests — troubleshooting guide

> December 2026 documentation note #040 for **AI Traffic Control**, dated 2026-11-17.
> Part of the December 2026 documentation improvement series (docs-only; no code changes).

## Overview

This note collects the practical troubleshooting guide for the ml inference unit tests area of
AI Traffic Control. The primary file for this area is `tests/unit/test_ml_inference.py`; start there, then follow
its imports/exports to the surrounding modules listed under "Related files".

Keeping this information in the repository (rather than in chat or a ticket)
means a new contributor can work through it without asking for tribal knowledge.

## What to check

- List the most common failure symptom seen for this area.
- Give the first diagnostic check to run before changing any code.
- Separate configuration problems from code problems in the steps below.
- Record a known-good state to compare against when debugging.
- End with the escalation path if the first checks do not resolve it.

## Related files

- `tests/unit/test_ml_inference.py` — primary implementation for this area
- `README.md` — project overview, setup, and scripts
- `CHANGELOG.md` — what changed, per release/PR series
- `docs/dec-2026-notes/` — the rest of this December 2026 documentation series

## Suggested follow-ups

- If any step above no longer matches the code, open a small docs PR to correct it.
- If a check fails repeatedly, convert it into an automated test or CI check.
- Link this note from any runbook or issue that touches this area.

## Companion checklist

See the [companion checklist](040-ml-inference-unit-tests-troubleshooting-guide-checklist.md) for the tick-box version of "What to check".
