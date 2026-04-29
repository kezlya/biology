---
description: Add biology term to vocabulary library
argument-hint: <term>
---

Add term `$ARGUMENTS` to `vocabulary/`.

Steps:
1. Normalize filename: lowercase, hyphens for spaces. Path: `vocabulary/<term>.md`.
2. If file exist, stop and tell user - show existing entry.
3. Write entry using format in `CLAUDE.md`:
   - Definition (plain language)
   - Etymology (root origin)
   - Domain (field)
   - Context (example sentence, why term matter)
   - Related (2-5 related terms, link if file exist)
   - Added: today's date
   - Quiz stats: 0/0
4. Confirm to user with one-line summary.

Keep entry short. One screen max. No filler.
