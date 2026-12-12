# Security scanner tool — maintenance checklist

> December 2026 documentation note #098 for **AI Traffic Control**, dated 2026-12-12.
> Part of the December 2026 documentation improvement series (docs-only; no code changes).

## Overview

This note collects the practical maintenance checklist for the security scanner tool area of
AI Traffic Control. The primary file for this area is `tools/security/security_scanner.py`; start there, then follow
its imports/exports to the surrounding modules listed under "Related files".

Keeping this information in the repository (rather than in chat or a ticket)
means a new contributor can work through it without asking for tribal knowledge.

## What to check

- Review recent changes to this area for anything that should be documented.
- Check dependencies used here for outdated or unpinned versions.
- Look for TODO/FIXME markers and either resolve or file them.
- Confirm error handling covers the failure modes this area can hit.
- Re-read this note and delete anything that is no longer true.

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

See the [companion checklist](098-security-scanner-tool-maintenance-checklist-checklist.md) for the tick-box version of "What to check".
