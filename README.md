# Hypothesis Validation Pipeline

A file-based pipeline of isolated Claude Code subagents for stress-testing scientific hypotheses. Built for self-directed learners who want sharper questions, not flattery.

Six subagents, each in its own context window, each with a narrow job, communicating only through markdown files. You write a raw idea; the pipeline turns it into a falsifiable hypothesis, scans the literature, attacks it, designs a test, synthesizes what you learned, and scores the run for personal telemetry.

## Install

Drop these files into your existing Claude Code project, preserving the directory layout:

```
.claude/agents/hypothesis-sharpener.md
.claude/agents/literature-scout.md
.claude/agents/red-team.md
.claude/agents/experiment-designer.md
.claude/agents/synthesizer.md
.claude/agents/scorer.md
.claude/commands/validate-idea.md
pipeline/_template/00_raw_idea.md
pipeline/_template/README.md
docs/scoring-rubric.md
docs/future-improvements.md
CLAUDE.md   # merge into your existing CLAUDE.md if you have one
README.md   # this file; rename if you have an existing README
```

After dropping the files, restart your Claude Code session (or run `/agents` to reload). The slash command `/validate-idea` and the six subagents will be available.

## Usage

```bash
# 1. Create a folder for a new hypothesis
mkdir -p pipeline/my-hypothesis
cp pipeline/_template/00_raw_idea.md pipeline/my-hypothesis/

# 2. Edit the raw idea
$EDITOR pipeline/my-hypothesis/00_raw_idea.md

# 3. In Claude Code, run:
/validate-idea my-hypothesis
```

The slash command runs six subagents in sequence: hypothesis-sharpener → literature-scout → red-team → experiment-designer → synthesizer → scorer. Each writes one numbered file (`01_sharpened.md` through `06_score.md`).

After completion, read `05_synthesis.md` (the user-facing artifact). The score in `06_score.md` is personal telemetry — track it over time to see how your thinking is evolving.

## The six agents

1. **hypothesis-sharpener** — turns vague ideas into falsifiable claims.
2. **literature-scout** — finds prior work, consensus, and counter-evidence. (Only agent with web access.)
3. **red-team** — attacks the hypothesis as hard as possible.
4. **experiment-designer** — designs the cheapest test that distinguishes the hypothesis from alternatives.
5. **synthesizer** — integrates everything into one actionable artifact.
6. **scorer** — applies a stable rubric, identifies the failure stage, produces personal telemetry.

Each agent reads only specified prior files and writes one output. No agent sees another agent's reasoning, only its artifacts.

## Scoring

The score is **personal telemetry about your own thinking over time**, not a verdict on the idea.

- Five stages are scored 0–3 each. Aggregate is 0–15.
- The **failure stage** (the earliest stage scoring below 2) is more diagnostic than the aggregate. It tells you specifically where your ideas tend to fall apart.
- The rubric in `docs/scoring-rubric.md` is versioned. Changes bump the version. Old scores are never retroactively recomputed under new versions.
- The scorer flags raw ideas that look pre-shaped to the rubric (the "score-shaped warning"). Real raw ideas are messy; if yours stop being messy, that's a flag.

If your ideas keep failing at sharpening, you're not specifying claims sharply enough. Failing at literature means you're not checking what's known. Failing at red-team means you're forming testable hypotheses but resting them on assumptions that don't survive scrutiny. Failing at experiment design means you can't operationalize them. See `docs/scoring-rubric.md` for the full diagnostic guide.

## Design principles

1. **Files-only handoff.** Auditable trail. You can read why each agent said what it said, push back, edit, rerun.
2. **Minimal tool access per agent.** Only `literature-scout` has network access. The others must reason from artifacts. This forces structural independence rather than five-prompts-of-the-same-model masquerading as five opinions.
3. **Each agent reads only specified prior artifacts.** No chain-of-thought leakage between agents. Independence by structure.
4. **Outputs are artifacts, not verdicts.** Sharpened claims, predictions, counter-evidence, experiment designs — never "good idea / bad idea."
5. **Anti-sycophancy clauses in every prompt.** Reduces, does not eliminate.
6. **Score is telemetry, not feedback.** The score sits at the end of the pipeline and goes nowhere. It does not feed back into the agents on subsequent runs. That keeps the loop open and prevents drift toward score-optimization.

## Known limitations

- **All agents share the same base model.** "Independence" is structural — different inputs, different rubrics, different tool access. It is not genuine epistemic diversity. Five Claudes with different prompts agree more than five different humans would. See `docs/future-improvements.md` for the multi-model plan that addresses this.
- **The literature-scout can hallucinate citations.** It is instructed to flag uncertain ones, but you must spot-check. Treat unverified citations as leads, not evidence.
- **Red-team objections may be plausible-sounding but wrong.** They are inputs to thinking, not authoritative critiques.
- **The pipeline cannot tell you if a research direction is a known dead end.** That requires field-specific tacit knowledge no agent reliably has.
- **Sycophancy bias is reduced, not eliminated.**

## How to use the output well

The pipeline's value comes from your engaging with what each agent produced — pushing back, editing the raw idea when an agent surfaces a confusion, re-running when the input changes. Running all six agents and reading only the synthesis defeats the design.

The `## Honest meta-note` section in `05_synthesis.md` is the most important section in the entire run. Read it slowly. It is where the pipeline tells you where it is weakest.

## Roadmap

See `docs/future-improvements.md`. Highest priority is multi-model validation: running parallel pipelines against Claude, Gemini, and OpenAI, then using a `cross-model-arbiter` to surface where the models disagree (genuine signal) rather than voting (which hides shared hallucinations). A Go CLI dispatcher is the natural fit given the project's stack.

## What this is not

Not peer review. Not a substitute for a real advisor. Not a verdict machine. It produces sharper questions, not answers — and a stable signal about how your thinking is evolving.
