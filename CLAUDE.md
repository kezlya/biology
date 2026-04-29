# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Personal biology learning library. Not code repo. Markdown notes only.

## Structure

- `vocabulary/` - one `.md` per term. Filename = term, lowercase, hyphenated.
- `research/` - deeper topic dives. One `.md` per topic.
- `quiz-log.md` - quiz history, scores, weak terms.
- `pipeline/<slug>/` - one folder per hypothesis under validation.
- `docs/scoring-rubric.md` - versioned rubric for the scorer.
- `docs/future-improvements.md` - roadmap.
- `.claude/agents/` - six pipeline subagents (hypothesis-sharpener, literature-scout, red-team, experiment-designer, synthesizer, scorer).

## Commands

Local slash commands in `.claude/commands/`:

- `/vocabulary <term>` or `/remember <term>` - add term to `vocabulary/`.
- `/research <topic>` - deeper writeup in `research/`.
- `/quiz` - weekly 10-question quiz. Log result in `quiz-log.md`.
- `/validate-idea <slug>` - run hypothesis-validation pipeline on `pipeline/<slug>/`.

## Vocabulary entry format

Each `vocabulary/<term>.md`:

```markdown
# <Term>

**Definition:** <plain-language>
**Etymology:** <root origin>
**Domain:** <field, e.g. cell biology>
**Context:** <where term appear, example sentence>
**Related:** <links to other terms>
**Added:** <YYYY-MM-DD>
**Quiz stats:** correct/total
```

## Quiz rules

- Pick 10 terms. Prefer weak terms (low correct/total ratio) + recent additions.
- Mix question types: definition, etymology, context, related.
- Update `quiz-stats` per term after each answer.
- Append session summary to `quiz-log.md`: date, score, weak terms.

## Writing style

- Plain language first, jargon second.
- Include etymology - roots anchor memory.
- Keep entries short. One screen max.

## Hypothesis-validation pipeline

File-based pipeline for validating scientific ideas. Components:

- `.claude/agents/` - six subagents (hypothesis-sharpener, literature-scout, red-team, experiment-designer, synthesizer, scorer).
- `.claude/commands/validate-idea.md` - orchestrator slash command.
- `pipeline/<slug>/` - one folder per hypothesis.
- `docs/scoring-rubric.md` - versioned rubric for the scorer.
- `docs/future-improvements.md` - roadmap.

### Standard workflow

1. User creates `pipeline/<slug>/`, copies `pipeline/_template/00_raw_idea.md` into it, fills it in.
2. User runs `/validate-idea <slug>`. Slash command pre-flights, then invokes six subagents in strict order. Each subagent reads only specified prior files and writes one numbered output.
3. User reads `05_synthesis.md` (user-facing artifact) and `06_score.md` (personal telemetry).

### Rules

- Do not invoke pipeline subagents out of order.
- Do not edit files produced by subagents. To change output, edit `00_raw_idea.md` and re-run.
- Do not modify `docs/scoring-rubric.md` casually. Every change requires version bump + changelog entry. Old scores never retroactively recomputed.
- User encouraged to read each artifact between runs and push back. Pipeline is collaborative, not autonomous.

### What this pipeline is not

Not peer review. Not substitute for real advisor. Not verdict machine. Produces sharper questions and personal telemetry on user's thinking - nothing more. The `## Honest meta-note` section in each `05_synthesis.md` is user's last protection against pipeline's own failures - most important section to read carefully.
