# Future Improvements

This document tracks planned extensions to the pipeline. Items here are not yet implemented; they are the roadmap.

## Multi-model validation (highest priority)

### Why

The current pipeline runs all agents on the same base model. Different system prompts shift the output distribution, but they cannot fix shared blind spots in the *training distribution*. If the base model has a wrong belief about, say, a specific piece of cell biology, all five agents will share it regardless of how they are prompted.

Running parallel pipeline runs against different model families (Claude, Gemini, GPT) addresses this directly: the models have different training data, different RLHF, different architectures, and different blind spots. Disagreement between models on the same artifact is genuine signal that the topic is contested or that one model is wrong.

### Approach

Treat each model's run as an independent pipeline. The folder structure becomes:

```
pipeline/<slug>/
├── 00_raw_idea.md
├── claude/
│   ├── 01_sharpened.md
│   ├── 02_literature.md
│   ├── 03_red_team.md
│   ├── 04_experiment.md
│   ├── 05_synthesis.md
│   └── 06_score.md
├── gemini/
│   └── ...
└── openai/
    └── ...
```

Each run uses the same agent definitions (the markdown prompts are model-agnostic) but a different harness. A new agent — `cross-model-arbiter` — reads all three `05_synthesis.md` files and produces:

- **Agreements:** what all three converged on. Higher confidence.
- **Disagreements:** where they diverged, and on what. Each disagreement is a flag for the user to investigate manually.
- **Single-model claims:** assertions only one model made. Often hallucinations; sometimes genuine insight one model had that others missed.

The arbiter does not pick a winner. It surfaces the structure of model disagreement.

### Why arbiter, not voting

Three-model voting is tempting but wrong. Two of three models can confidently agree on a hallucination if they share training data (which they substantially do — the public internet). Voting hides this; the arbiter exposes it by forcing the disagreement into the user's view.

### Implementation notes

- The Gemini and OpenAI runs likely require a separate orchestration layer outside Claude Code (Claude Code is Anthropic-specific). Options include a thin Python or Go script that takes the agent prompts as input and dispatches to each model's API, writing results to the appropriate subfolder. Given the user's Go and GCP background, a Go CLI dispatcher is natural.
- The agent prompts are already model-agnostic (they are just system prompts; nothing assumes a specific model's behavior). The harness is what changes per model.
- Cost: three runs is roughly 3x the API spend per hypothesis. Worth it for high-stakes ideas, overkill for casual ones. The slash command should support a `--multi-model` flag.

### Open question

Does the literature-scout's web access introduce model-specific bias? Different models likely have different web-search backends. This is a feature (genuinely different evidence) but also a confound (we cannot tell whether disagreement is from model or from search tool). Worth documenting in the arbiter's output.

## Score tracking and longitudinal analysis

### Why

Currently, scores live inside individual hypothesis folders. There is no aggregate view of "how am I getting better over time."

### Approach

A `scores/` directory at repo root containing a single append-only `history.jsonl` file. After each pipeline run, the scorer (or a separate small agent) appends a line:

```json
{"date": "2026-04-27", "slug": "lipid-raft-signaling", "rubric_version": "1.0", "stages": [3,2,2,3,2], "aggregate": 12, "failure_stage": "none"}
```

Append-only is critical. Never edit past entries. Never delete entries because an idea was "embarrassing in retrospect." The history is honest only if it is complete.

A small Go CLI tool reads `history.jsonl` and produces:
- Aggregate score over time (sparkline).
- Failure stage frequency (which stages most often catch your ideas).
- Rubric-version-aware grouping (so scores under v1.0 and v2.0 are not falsely compared).

This is the actual telemetry payoff of the scoring system.

## Cross-hypothesis learning

### Why

Right now each hypothesis is independent. But your tenth hypothesis in molecular biology should benefit from what the literature scout found on the first nine.

### Approach

A `knowledge/` directory at repo root with markdown notes the user writes (or the synthesizer suggests) summarizing findings that generalize beyond a single hypothesis. The literature-scout, on subsequent runs, reads this directory before searching the web — so it can flag "you have already established X in `knowledge/cell-cycle-checkpoints.md`" instead of re-discovering it.

Risk: this re-introduces context coupling between runs and could amplify shared mistakes. Mitigation: `knowledge/` notes are user-curated and explicitly versioned. The literature-scout treats them as one source among many, not as ground truth.

## Domain-specific scout variants

### Why

The current `literature-scout` is general-purpose. A molecular biology hypothesis benefits from search strategies that target PubMed, BioRxiv, and specific review journals. A computer science hypothesis benefits from arXiv and specific conference proceedings.

### Approach

Variant scouts: `literature-scout-biology`, `literature-scout-cs`, etc. Each is a subagent with the same output schema but a domain-specific search strategy section. The orchestrator (or the user) picks the right variant based on the field declared in `00_raw_idea.md`.

Low priority. The general scout works; specialization is a refinement.

## Hook-based pre-registration enforcement

### Why

The experiment-designer asks the user to pre-register before running the test. Currently this is a request; nothing enforces it.

### Approach

A Claude Code hook on the synthesizer's stop event that checks: did the user create a `pre-registration.md` file in the folder before invoking subsequent runs that update the idea? If not, warn them.

Speculative — depends on whether hooks support this kind of cross-run state check. Worth exploring.

## Anti-gaming heuristics for the scorer

### Why

The user has explicitly worried about score-gaming (writing raw ideas that are pre-shaped to score well). The scorer has a `score-shaped warning` field, but its detection is heuristic.

### Approach

Track over time: does the user's raw-idea quality (as judged by sharpener gaps in `01_sharpened.md`) trend toward zero? If raw ideas stop having identifiable gaps, that is a warning sign — real ideas have gaps, ideas written for the rubric do not.

A periodic agent (`meta-scorer`?) reads the score history and flags suspicious patterns. Speculative.

## What is explicitly out of scope

- **Replacing peer review.** This pipeline produces sharper ideas; it does not produce publishable work. Multi-model agreement is not peer review.
- **Replacing a real advisor.** Even with three models, the pipeline lacks the field-specific tacit knowledge of "this is a known dead end." That gap is not addressable by adding more models.
- **Producing verdicts.** No future improvement should add a "this idea is good/bad" output. The score is telemetry about the user's process, not a judgment of the idea.
- **Auto-publishing or auto-submitting anywhere.** This is a thinking aid, not an output pipeline.
