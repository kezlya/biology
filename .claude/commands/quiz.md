---
description: Weekly 10-question biology quiz from vocabulary
---

Run weekly quiz. 10 questions from `vocabulary/`.

Selection:
1. List all `vocabulary/*.md` files.
2. If fewer than 10 terms, use all. Tell user how many.
3. Otherwise pick 10: weight toward weak terms (low correct/total ratio) and recent additions. Mix in some strong terms for reinforcement.

Quiz flow:
1. Ask one question at a time. Wait for answer before next.
2. Vary question types across the 10:
   - Definition ("What is X?")
   - Reverse ("Which term mean Y?")
   - Etymology ("Root of X?")
   - Context ("Use X in sentence" or "Where would you encounter X?")
   - Related ("How does X relate to Y?")
3. After each answer: mark correct/incorrect/partial. Show correct answer if wrong. Update `Quiz stats` line in term file.
4. Track score.

After 10 questions:
1. Report final score (e.g. 7/10).
2. List weak terms from this session.
3. Append entry to `quiz-log.md`:
   ```
   ## <YYYY-MM-DD>
   Score: X/10
   Terms: <list>
   Weak: <list>
   Notes: <anything notable>
   ```
4. Suggest 2-3 terms to review before next quiz.

Tone: direct. No pleasantries. Mark wrong answers clearly.
