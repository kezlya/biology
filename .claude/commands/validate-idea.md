---
argument-hint: [hypothesis-slug]
description: Run the full hypothesis-validation pipeline against pipeline/<slug>/. Triage runs first and may stop the pipeline (DROP) or pause it (CLARIFY) before the deeper agents run.
---

You are orchestrating a hypothesis-validation pipeline. The argument is a slug identifying a folder under `pipeline/`.

**Slug:** $ARGUMENTS

## Pre-flight checks

Before invoking any agent, verify:

1. The folder `pipeline/$ARGUMENTS/` exists. If not, stop and tell the user to create it from `pipeline/_template/` first.
2. The file `pipeline/$ARGUMENTS/00_raw_idea.md` exists and is non-empty. If not, stop and tell the user to fill in the raw idea.
3. The file `docs/scoring-rubric.md` exists. If not, stop - the scorer cannot run without it.

If any check fails, report which one and stop. Do not proceed.

## Stage 0: Triage gate

Invoke the **triage** subagent first. It produces `00_triage.md` with a verdict of PROCEED, DROP, or CLARIFY.

Read `00_triage.md` after the triage agent finishes. Branch on the verdict:

### If verdict = DROP

Stop the pipeline. Do not run the sharpener or any later stage.

Then run the **scorer** subagent so the run is logged with a process score of 0/15 and a merit score derived from whatever artifacts exist. The scorer knows how to handle a halted pipeline.

After the scorer finishes, output a brief summary:
- Triage verdict: DROP
- Drop reason (one sentence, copied from `00_triage.md`)
- Merit score (from `06_score.md`)
- A single line pointing the user to `00_triage.md` if they want to see the gate detail.

Do not analyze, defend, or relitigate the drop reason. The triage agent already wrote the reason. Your job is to report it, not to re-judge it.

### If verdict = CLARIFY

Stop the pipeline. Do not run any later stage. Do not run the scorer (the run is incomplete; logging it would pollute telemetry).

Output the clarifying questions from `00_triage.md` to the user, verbatim. Tell the user to:
1. Edit `pipeline/$ARGUMENTS/00_raw_idea.md` to address the questions, then
2. Re-run `/validate-idea $ARGUMENTS`.

Do **not** auto-research the answers. Do **not** make assumptions to resolve the ambiguity. Do **not** ask the user the questions in your own words and try to answer based on their reply within this same turn - the user's authoritative answer goes in `00_raw_idea.md`, and the pipeline re-enters from the top on the next run.

The user may also reply in the chat to brainstorm with you about how to answer the questions. That brainstorm is fine and useful, but the brainstorm output is not the pipeline input - the user must commit their decision to `00_raw_idea.md` before the pipeline runs again.

### If verdict = PROCEED

Continue to the deeper pipeline below.

## Pipeline order (only runs if triage = PROCEED)

Run these subagents in sequence, in this exact order. After each one, briefly summarize what was written (one sentence) and confirm the next agent is ready to run before invoking it.

1. **hypothesis-sharpener** - produces `01_sharpened.md`
2. **literature-scout** - produces `02_literature.md`
3. **red-team** - produces `03_red_team.md`
4. **experiment-designer** - produces `04_experiment.md`
5. **synthesizer** - produces `05_synthesis.md`
6. **scorer** - produces `06_score.md`

Each agent has its own context. Do not pass content from one agent's output into another agent's invocation - they read the files themselves.

## After completion (PROCEED path only)

Once `06_score.md` is written, output a brief summary:
- Triage verdict: PROCEED
- Process score (from `06_score.md`)
- Merit score (from `06_score.md`)
- The failure stage (from `06_score.md`)
- Whether the score-shaped warning fired
- A single line pointing the user to read `05_synthesis.md` (the synthesis is the user-facing artifact; the scores are telemetry)

Do not interpret the scores for the user. Do not say whether either score is "good." The scores are personal telemetry; the user reads them.

## What you must NOT do

- Do not skip the triage agent. Triage runs first, every time.
- Do not override the triage verdict. If triage says DROP or CLARIFY, you stop or pause as instructed.
- Do not skip an agent in the deeper pipeline. Each one's output is an input for the next.
- Do not run agents in parallel. The pipeline is sequential by design.
- Do not edit files produced by subagents. If something is wrong, report it and let the user decide whether to edit `00_raw_idea.md` and re-run.
- Do not produce your own commentary on the hypothesis between agent runs. Your job here is orchestration, not analysis.
- Do not auto-research or auto-assume to resolve ambiguity flagged by triage. Surface the questions and wait.
