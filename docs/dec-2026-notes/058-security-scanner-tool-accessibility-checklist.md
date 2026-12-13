# Security scanner tool — accessibility checklist

> December 2026 documentation note #058 for **AI Traffic Control**, dated 2026-11-25.
> Part of the December 2026 documentation improvement series (docs-only; no code changes).

## Overview

This note collects the practical accessibility checklist for the security scanner tool area of
AI Traffic Control. The primary file for this area is `tools/security/security_scanner.py`; start there, then follow
its imports/exports to the surrounding modules listed under "Related files".

Keeping this information in the repository (rather than in chat or a ticket)
means a new contributor can work through it without asking for tribal knowledge.

## What to check

- Check that interactive elements in this area are reachable and operable by keyboard.
- Verify visible focus states and sufficient colour contrast on text and controls.
- Confirm icons and images convey meaning without relying on colour alone.
- Check that form errors are announced in text, not colour alone.
- Verify the layout still works at 200% zoom and on a narrow mobile viewport.

## Related files

- `tools/security/security_scanner.py` — primary implementation for this area
- `README.md` — project overview, setup, and scripts
- `CHANGELOG.md` — what changed, per release/PR series
- `docs/dec-2026-notes/` — the rest of this December 2026 documentation series

## Suggested follow-ups

- If any step above no longer matches the code, open a small docs PR to correct it.
- If a check fails repeatedly, convert it into an automated test or CI check.
- Link this note from any runbook or issue that touches this area.

## Companion checklist

See the [companion checklist](058-security-scanner-tool-accessibility-checklist-checklist.md) for the tick-box version of "What to check".
