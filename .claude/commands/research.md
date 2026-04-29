---
description: Deeper research writeup on biology topic
argument-hint: <topic>
---

Research topic `$ARGUMENTS`. Write to `research/<topic>.md` (lowercase, hyphenated).

Steps:
1. If file exist, ask user: extend or replace?
2. Write structured note:
   - `# <Topic>`
   - **Summary:** 2-3 sentences
   - **Key concepts:** bullet list, each with 1-line explanation
   - **Mechanisms / process:** step-by-step if applicable
   - **Related vocabulary:** link to `vocabulary/` entries, create stubs for missing terms
   - **Open questions:** things worth follow-up
   - **Sources:** if used WebSearch/WebFetch, list URLs
3. For every key term used, check if vocab entry exist. Create stub if missing (prompt user).
4. End with one-line summary to user.

Use WebSearch if topic need current info. Prefer textbook-level accuracy.
