# Scoring Rubric

**Version:** 2.0
**Last changed:** 2026-04-28

## Why this document exists

The scorer agent applies this rubric to produce a stable signal about how the user's ideas evolve over time. The rubric must not be edited casually - every change invalidates historical comparisons.

## Rules for changing this rubric

1. Every change bumps the version number (1.0 -> 1.1 for clarifications, 1.0 -> 2.0 for criteria changes).
2. Every change is logged in the `## Changelog` section at the bottom with date and reason.
3. Old scores under v1.x are not retroactively recomputed under v2.x. They live as v1.x scores forever.
4. If you find yourself wanting to change the rubric to make a particular idea score higher, stop. That is exactly the failure mode this versioning prevents.

## How scoring works

Two scores are produced.

**Process score (0-15):** Five stages, each scored 0-3. Measures whether the agents executed their assigned jobs well. This is the original v1.x score, preserved for back-compatibility and pipeline-quality tracking.

**Merit score (0-9):** Three axes, each scored 0-3. Measures whether the underlying idea is worth pursuing. New in v2.0. The user explicitly defined these axes: impact, effort, provability.

The two scores are reported separately. A high process score with a low merit score means "the pipeline ran well on a low-value idea." That combination is informative and the rubric must surface it cleanly rather than collapsing the two.

A separate **triage outcome** is also recorded (PROCEED, DROP, or CLARIFY). When triage drops or clarifies, the pipeline does not run the full sequence and the process score covers only the stages that ran.

A score of 2 means "this stage produced what it was supposed to produce, with normal limitations." A score of 3 is reserved for unusually strong work. A score of 1 means "this stage produced something but it has significant problems." A score of 0 means "this stage failed to produce useful output, often because the upstream input was insufficient."

Scoring is conservative. When in doubt between two scores, the lower one wins.

---

## Stage 0: Triage (`00_triage.md`)

Triage is a gate, not a normal stage. It outputs one of three verdicts.

- **PROCEED:** The pipeline runs all subsequent stages.
- **DROP:** The pipeline stops. No further stages run. Drop reasons must be specific (idea has an established name, claim is not falsifiable in principle, validation is not tractable for a self-learner).
- **CLARIFY:** The pipeline pauses. The triage agent surfaces specific questions for the user. The user answers (typically by editing `00_raw_idea.md` and re-running) before the pipeline resumes. The triage agent does not auto-research or auto-assume to resolve ambiguity.

Triage applies its own rubric internally (novelty, falsifiability-in-principle, tractability - each 0-3). That internal rubric is documented in the triage agent spec. Triage scores are reported in `06_score.md` for telemetry but are not folded into the process score.

## Stage 1: Sharpening (`01_sharpened.md`)

**0 - Failed:** No sharpened claim, or the claim is not falsifiable in any form, or the agent could not extract a hypothesis from the raw idea.

**1 - Weak:** A sharpened claim exists but remains vague (does not name variables, does not specify magnitude or conditions). Implicit assumptions section is sparse or generic. Falsification conditions are not concrete.

**2 - Adequate:** Claim is falsifiable and names the relevant variables. Implicit assumptions are identified. Falsification conditions are observable in principle, even if hard to test in practice. Open questions are surfaced rather than papered over.

**3 - Strong:** Claim is sharply falsifiable and operationalized. Multiple separable claims were identified and split if the raw idea conflated them. Implicit assumptions include non-obvious ones. Falsification conditions are not just observable but specific enough that the user could imagine the data.

## Stage 2: Literature (`02_literature.md`)

**0 - Failed:** No citations, all citations appear hallucinated, or the search strategy missed the obvious primary sources.

**1 - Weak:** Some citations but coverage is shallow. Established consensus is asserted without specific sources. Counter-evidence section is missing or generic. No mention of conflicts between sources even when likely.

**2 - Adequate:** Every factual claim cites a source. Established consensus is sourced. At least some prior attempts or counter-evidence is surfaced. Confidence notes flag areas of uncertainty honestly.

**3 - Strong:** Citations are primary where possible. Search strategy was non-trivial (multiple subfields, alternative terminology). Source conflicts are surfaced rather than papered over. Adjacent unsolved problems are identified, not just the on-topic literature. The agent flags its own likely blind spots.

## Stage 3: Red team (`03_red_team.md`)

**0 - Failed:** No real objections; the "red team" output is hedged praise.

**1 - Weak:** Generic objections that could apply to any hypothesis. Steelman of the opposite is weak or formulaic. Confounds section lists possibilities without ranking plausibility.

**2 - Adequate:** Strongest objection is concrete and grounded in either the literature or a specific logical flaw. Confounds are specific to this hypothesis. Hidden load-bearing assumptions are identified. Steelman is uncomfortable to read.

**3 - Strong:** Strongest objection is grounded in the literature scan and identifies a specific known result the hypothesis must contend with. Steelman is genuinely strong - could plausibly be the correct view. Methodological flaws section identifies issues that would have undermined a naive test even if the hypothesis is true.

## Stage 4: Experiment design (`04_experiment.md`)

**0 - Failed:** No discriminating prediction (the hypothesis and its leading alternative both predict the same observation). No feasible test for a self-learner.

**1 - Weak:** Discriminating prediction exists but is weak (alternatives could plausibly produce the same result). Minimum viable test is hand-wavy. Pre-registration commitments are absent or vague. No cheaper proxies offered when the main test is infeasible.

**2 - Adequate:** Discriminating prediction is real. Minimum viable test is concrete and feasible for a self-learner. Positive and negative results are observable. Pre-registration commitments include sample size or scope and stopping rules. Ambiguous outcomes are flagged.

**3 - Strong:** Discriminating prediction cleanly distinguishes the hypothesis from the leading alternative and could not plausibly be produced by a third explanation the red team raised. Test is cheap. Pre-registration is rigorous enough to make goal-post-moving costly. Cheaper proxies are offered with honest weakening of evidence.

## Stage 5: Synthesis (`05_synthesis.md`)

**0 - Failed:** Output is a verdict ("good idea / bad idea") rather than a sharper map. Or the synthesis ignores the red team's strongest objection. Or the "next concrete action" is generic ("do more research").

**1 - Weak:** Synthesis integrates some prior artifacts but glosses over conflicts. Next action is specific but does not address the most important gap. Honest meta-note is shallow or absent.

**2 - Adequate:** Synthesis integrates the red team's objections and the literature's caveats into the hypothesis statement. Next concrete action is specific, doable in under a week, and addresses a real gap. Honest meta-note flags at least one weakness in the pipeline's output.

**3 - Strong:** Synthesis genuinely sharpens the hypothesis rather than just summarizing. Next action is the right action - not just *a* specific action but the one that would teach the user the most. Honest meta-note identifies a specific failure mode in this run that the user should weight when acting on the output.

---

## Merit score (new in v2.0)

The merit score answers: "is this idea worth pursuing?" It is computed by the scorer regardless of whether the process score was high or low. It is reported alongside, not multiplied into, the process score.

### Impact

**0 - None:** If the hypothesis turned out to be confirmed, nothing changes. The claim is either tautological, already known, or already known to be wrong.

**1 - Local:** Confirmation would change the user's own understanding but would not be informative to anyone else.

**2 - Field-relevant:** Confirmation would be a meaningful contribution within a niche or subfield. People working in that area would care.

**3 - Field-shifting:** Confirmation would change how a field thinks about a topic, or open new lines of research.

### Effort to validate

**3 - Trivial:** A few hours of work with public data and a calculator.

**2 - Moderate:** A few days to a few weeks of careful reading, calculation, or simple experiment.

**1 - Substantial:** Months of focused work, or specialized equipment / data the user could acquire with effort.

**0 - Career-scale:** Years of work, or equipment / collaborations the user does not realistically have. (Effort and impact often correlate; the user values knowing both.)

Note: this axis runs high-to-low so that "high merit" is consistent across all three axes (high impact, high tractability, high provability all = good).

### Provability

**0 - None:** No path to discriminating evidence exists, even in principle. The claim is unfalsifiable as stated.

**1 - Indirect:** Only indirect evidence is available. Multiple alternative explanations cannot be ruled out by the available evidence types.

**2 - Plausible path:** A discriminating test exists in principle, with some constraints on data quality or access.

**3 - Clean test:** A discriminating test exists, is achievable by the user, and produces a clear pass/fail signal.

---

## How to read your scores over time

The aggregate process score is for convenience. The diagnostic field is the **failure stage**.

- If your ideas keep failing at sharpening: you are not yet specifying claims sharply enough to be tested.
- If your ideas pass sharpening but fail at literature: you are not checking what's already known before forming hypotheses. (Or your hypothesis-generation is detached from the field's current state.)
- If your ideas pass literature but fail at red-team: you are forming testable, novel hypotheses but they rest on assumptions that don't survive scrutiny.
- If your ideas pass red-team but fail at experiment design: you are forming defensible hypotheses but cannot operationalize them - common when the hypothesis is theoretically interesting but practically vague.
- If your ideas pass everything but the synthesis flags issues: you are doing well; the remaining feedback is incremental.

Track these over months. Patterns of failure tell you what skill to work on next.

The merit score tracks a different axis. A high process / low merit pattern over many ideas means: you are getting good at the form of inquiry but choosing low-value targets. A low process / high merit pattern means: your instincts are good but your articulation is weak.

A high triage drop rate is also informative. If many ideas drop on Novelty, you are not surveying prior work before forming hypotheses. If many drop on Falsifiability, you are forming aesthetic preferences and calling them claims. If many drop on Tractability, you are reaching beyond what a self-learner can validate.

## What this rubric does not capture

- Whether the user's intuition was right despite poor articulation.
- Whether a domain expert would consider the question worth their time. (The rubric tries to approximate this with the Impact axis, but a rubric is not a peer.)
- Whether pursuing this idea is the best use of the user's time relative to other ideas they could pursue.

These are real and the rubric only partly captures them. The rubric is a fixed signal across many runs, not a verdict.

## Changelog

- **v2.0 (2026-04-28)** - Added Stage 0 (triage gate) with PROCEED/DROP/CLARIFY verdicts. Added Merit score (Impact, Effort, Provability), reported separately from the Process score. Reason: v1.0 measured only process rigor; the user observed that a known-falsified idea ("planetary atom model" lineage) could score 15/15 on process while having no merit. The merit dimension and the triage gate together address that gap.
- **v1.0** - Initial rubric. Five stages, 0-3 each, conservative scoring, failure-stage field as primary diagnostic.
