# Sharpened hypothesis

## Sharpened claim

The raw idea conflates three separable claims. Each is listed below. Claim 2 is the crux: it is the only one that makes a prediction the pointer framing makes but a standard parallel-GRN model does not.

**Claim 1 (re-description, not novel):** Cell-state determines which promoters fire, which alters cell-state, which determines the next round of promoter activation - i.e., gene regulation is a state-reactive feedback loop. This is mechanistically equivalent to standard GRN dynamics and yields no discriminating prediction.

**Claim 2 (the crux - potentially novel):** The genome behaves as a state-indexed sequential address table: given a full snapshot of cell state at time T, the identity and approximate order of the next activated promoter set is more predictable than what can be recovered from any proper subset of that state (e.g., a single upstream signal, or the current transcription factor concentration profile alone). Specifically, the pointer framing predicts that promoter activation order during development is constrained and low-entropy conditional on full cell-state, but appears stochastic conditional on partial cell-state - in a way that a parallel-GRN model (where each gene module is independently regulated by its own upstream logic) does not require. A parallel-GRN model allows each module to fire in any order consistent with its upstream regulators being satisfied; the pointer model predicts a tighter global ordering enforced by the full-state selector.

**Claim 3 (extension, partially independent):** Aging is caused specifically by degradation of the state-to-promoter mapping (selector noise), not merely by accumulation of molecular damage or stochastic transcriptional variation per se. This predicts that age-associated transcriptional noise should be correlated across promoters that share state-sensitivity but are not co-regulated in any single GRN module - a signature absent from simple transcriptional noise models.

All three claims require separate treatment. Claim 1 should be set aside. Claims 2 and 3 are the ones worth pursuing.

---

## Implicit assumptions

- The "full cell state" is in principle measurable or approximable - that a sufficiently complete multi-omic snapshot (transcriptome, proteome, metabolome, chromatin accessibility, ion gradients) captures enough of the relevant selector to make the prediction testable.
- The state-to-promoter map is approximately reproducible across cells of the same type and developmental stage - i.e., the pointer table is not per-cell-idiosyncratic. Without this, no population-level test is possible.
- There is a meaningful distinction between "sequential address-table behavior" and "parallel multi-module GRN behavior" that is detectable in real data, not just a difference in conceptual framing.
- Promoter activation order during development is a real, ordered phenomenon - not simply an artifact of developmental timing driven by independent upstream signals that happen to arrive sequentially.
- The selector degradation hypothesis for aging assumes that a single degradation mechanism (state noise) is sufficient to explain the diversity of aging phenotypes, rather than aging being a sum of independent parallel failures.
- The computational analogy (pointer, address table, linked list) maps onto biology in a way that preserves predictive structure, not just descriptive vocabulary.

---

## Concepts requiring definition

**"Cell state"** - Used to mean the complete instantaneous configuration of a cell: transcriptome, proteome, post-translational modifications, metabolite concentrations, ion gradients, and chromatin accessibility. This is an unusually broad definition. For testability, it must be operationalized as a finite measurable vector. Proposed working definition: the high-dimensional vector produced by simultaneous single-cell multi-omic profiling (scRNA-seq + scATAC-seq + spatial proteomics at minimum). Any test that uses only one layer (e.g., transcriptome alone) is testing a proxy, not full state.

**"Pointer"** - Used analogically to mean: a cell-state-dependent selector that determines which genomic locus is activated next. Proposed working definition: a function f(state_T) -> {promoter set, approximate activation order} such that f is more accurate when conditioned on full state than on any partial state. This is the falsifiable content; the word "pointer" is otherwise just a label.

**"Next promoter"** - Ambiguous. Proposed definition: the set of promoters that transition from inactive to active (as measured by nascent RNA, ATAC-seq accessibility change, or H3K27ac gain) within a defined time window (e.g., 30-60 minutes) following a cell-state measurement. "Next" implies temporal ordering; the model must specify a time horizon or it is unfalsifiable.

**"Selector"** - The mechanism by which cell state determines which promoter fires. In the pointer framing, this is the entire cis-regulatory and trans-factor combinatorial apparatus. Proposed definition: the mapping from full cell-state vector to probability distribution over next-active promoter sets. Treating this as a single "selector" rather than a collection of independent per-gene regulatory logics is exactly what distinguishes the pointer model from a parallel-GRN model.

**"State noise"** - Used in the aging claim to mean degradation of the selector's fidelity. Must be distinguished from (a) stochastic transcriptional bursting (a normal, age-independent phenomenon), (b) accumulated somatic mutation, and (c) epigenetic drift. Proposed definition: the residual variance in promoter activation order that is not explained by full cell-state, measured cross-sectionally across cells of matched type and age.

**"Parallel-GRN model"** - The comparison class must be defined precisely. Proposed definition for contrast purposes: a model in which each gene or gene module is regulated by its own upstream logic circuit, and those circuits operate simultaneously and largely independently. This model does not predict global ordering constraints on promoter activation beyond what each module's own upstream signal imposes. The pointer model predicts additional global ordering constraints.

---

## What it would mean if false

For Claim 2:
- Full cell-state snapshots do not predict promoter activation order better than the best single-layer proxy (e.g., TF concentration profile alone). The additional predictive information from multi-omic full state is negligible.
- During development, the order in which gene modules activate is not more constrained than what each module's own upstream regulators predict independently. Permuting module activation order (in simulation or perturbation) does not disrupt downstream cell fate.
- Single-cell transcriptomics time-courses show that the conditional entropy of "which promoter fires next" given full measured state is not substantially lower than the conditional entropy given any major single-layer input. The state-indexed map does not exist as a global structure.

For Claim 3:
- Age-associated transcriptional noise is not correlated across state-sensitive promoters that lack shared GRN module membership. The noise pattern in aging is explained entirely by known per-gene stochastic mechanisms, independent somatic mutation rates, or module-level dysregulation without any global selector failure signature.
- Interventions that reduce age-associated transcriptional noise (e.g., partial reprogramming) do not restore ordered promoter activation sequences in a way that tracks cellular rejuvenation.

If both of these hold, the pointer framing reduces to re-labeling and should be abandoned.

---

## What it would mean if true

For Claim 2:
- Multi-omic cell-state vectors predict the identity and approximate order of the next-activated promoter set significantly better than any single-layer input, across multiple developmental transitions in multiple organisms. This would be a practical result: it would imply that full-state integration is necessary (not merely useful) for predicting developmental gene expression dynamics.
- Synthetic perturbation of cell state in directions that diverge from the natural developmental trajectory would produce promoter activation errors at rates predictable from the magnitude of state-space displacement, not from proximity to any single upstream regulator. This would support the existence of a global state-to-promoter map.
- Note: this supports Claim 2, but does not prove the pointer framing is the correct mechanistic model. It is consistent with any model that requires full-state integration for promoter selection.

For Claim 3:
- The cross-promoter correlation structure of transcriptional noise would shift with age in a specific pattern: increased correlation among state-sensitive promoters that are not co-regulated by any known GRN module. This pattern would be absent in young cells and in cells with experimentally stabilized epigenomes.
- Partial reprogramming experiments (Yamanaka factor transient expression) would produce a measurable reduction in this cross-promoter noise correlation before any other aging hallmarks reverse - because selector restoration would precede downstream phenotypic effects.

---

## Open questions for the user

1. **The discriminating prediction question (crux from triage).** Can you state a concrete number or threshold? For example: "full cell-state predicts next-active promoter set with X% accuracy, versus Y% for TF-profile-only." Without a magnitude, the prediction is unfalsifiable. What order-of-magnitude difference would convince you the pointer framing is doing real work?

2. **What counts as "full cell state" in a real experiment?** Single-cell multi-omics is incomplete (proteome is not fully captured, metabolome is even harder). At what coverage does the test become valid vs. invalid? If you cannot reach "full state" experimentally, is there a proxy that is good enough, and how would you argue it is?

3. **How do you define "sequential" vs. "parallel"?** The parallel-GRN model still produces temporal ordering of gene activation because upstream signals arrive in sequence. What observable signature distinguishes "sequential because the global state-indexed selector enforces it" from "sequential because independent upstream signals happen to arrive one at a time"? This is the sharpest version of the crux and the user has not answered it.

4. **The aging claim requires a comparison class.** The Horvath clock and transcriptional noise aging literature already describe age-associated noise. What specific pattern in the noise would confirm Claim 3 (selector degradation) rather than any of the existing noise hypotheses? Correlation across state-sensitive but GRN-module-non-overlapping promoters was proposed above - does that operationalization match your intuition?

5. **Multicellular coordination.** The raw idea focuses on single-cell state loops. In a developing organism, cell-to-cell signaling (morphogen gradients, juxtacrine signaling, mechanical forces) is part of what a given cell "reads." Does the pointer model treat intercellular signals as inputs to the state vector (in which case the state space is enormous and partially extrinsic), or does it claim that intrinsic state alone is the selector? This changes the tractability of the hypothesis entirely.

6. **Determinism vs. stochasticity.** Is the state-to-promoter map claimed to be deterministic (same full state always produces same next promoter), stochastic with a specific distribution, or attractor-based (state visits a basin and the basin determines the promoter set)? Each of these makes different predictions about single-cell variance and is falsified by different data. The raw idea leaves this unresolved.

7. **What would it take to falsify Claim 2 in publicly available data?** Describe a specific dataset (e.g., a mouse embryogenesis single-cell time-course) and a specific analysis (e.g., mutual information between full multi-omic state at t=0 and promoter activity at t+1h) that would, if it returned a null result, cause you to abandon the pointer framing. Naming the falsifying experiment in advance is the strongest discipline the pipeline can impose at this stage.
