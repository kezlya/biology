# Synthesis

## The hypothesis as it now stands

The original intuition - that an atom and a solar system share some deep structural kinship - contains one well-grounded piece, one already-falsified piece, one category-incoherent piece, and one unfalsifiable piece. They should be held separately.

**The well-grounded piece (claim 2):** The two-body inverse-square force problem produces mathematically identical classical orbital solutions regardless of whether the force is gravitational or electromagnetic. This is not speculative - it is established classical mechanics captured in Bertrand's theorem and the shared SO(4) symmetry of the Kepler problem and the hydrogen atom. The atom-solar-system visual analogy reflects this real mathematical equivalence, but only in the two-body, classical-mechanics limit. This is the legitimate core of the original intuition.

**The already-falsified piece (claim 1):** The ratio of electron orbital radius to proton radius in hydrogen (ground state) is approximately 62,000. The ratio of Earth's orbital distance to the Sun's radius is approximately 215. These differ by a factor of roughly 290. The specific structural ratio that was supposed to be preserved across scales is not preserved. This is calculable directly from standard constants and has been confirmed by a textbook problem. The ratios can be made to match by choosing a sufficiently large quantum number n, but that n has to be chosen specifically to produce the match, which means nothing is being predicted.

**The category-incoherent piece (claim 3):** The claim that "splitting the Sun" produces remnants analogous to protons (charged, energy-producing) and neutrons (neutral, inert) does not survive contact with the actual physics of stellar remnants. Neutron stars are classified by mass, density, and pressure support mechanism - not by electric charge. Stellar collision outcomes include black holes, hypermassive neutron stars, kilonovae, and gamma-ray bursts, distributed continuously as a function of progenitor mass, not split into two clean categories. The proton/neutron distinction is a quantum chromodynamic property; stellar remnant classification is a general relativistic and nuclear physics property. These are not parallel classification systems.

**The unfalsifiable piece (claim 4):** A claim that nature is self-similar across atomic, stellar, and galactic scales is not currently testable as stated because no quantitative matching threshold is defined, no mechanism is proposed, and the most developed formal version of this claim (Oldershaw's Self-Similar Cosmological Model) has been published since 1987 and not adopted by mainstream astrophysics. Additionally, galaxies and solar systems are not interchangeable comparison points: galaxy rotation curves do not follow Keplerian inverse-square predictions - they are flat at large radii, which is one of the primary pieces of evidence for dark matter - whereas solar system dynamics are well-described by Kepler's laws. Including "galaxy" in the comparison imports a known counter-example.

The original intuition is most defensibly read as: the mathematical structure of the two-body inverse-square problem is the same whether the force is gravity or electromagnetism, and this is a genuinely beautiful and non-trivial fact about physics. The visual analogy between Bohr diagrams and solar-system diagrams is a downstream product of that mathematical equivalence, not independent evidence for something deeper.

---

## What we learned that the user did not know

1. **The orbital ratios have been calculated and do not match.** Atom: ~62,000. Earth-Sun: ~215. Factor of ~290 discrepancy. This is not an estimate - it follows directly from published constants. The user did not have these numbers.

2. **The Bohr model was explicitly designed to look like a solar system.** Bohr built it that way in 1913 because planetary analogies were the only available conceptual vocabulary for orbiting systems at the time. The visual resemblance is partly a product of pedagogy, not solely of nature.

3. **The mathematical equivalence the user intuited (claim 2) is already fully established and named.** The two-body inverse-square problem has the same classical solution for gravity and electromagnetism. This goes deeper than Kepler's laws: both systems share SO(4) symmetry (the Laplace-Runge-Lenz vector is conserved in any inverse-square force), which explains the accidental degeneracy of hydrogen energy levels. This is real, known, and beautiful. It is not new.

4. **The analogy partially recovers at high quantum numbers (Rydberg atoms).** At very large principal quantum number n, the electron wavefunction approximates classical orbital behavior, as Bohr's correspondence principle predicts. Rydberg atoms with n in the hundreds can have orbital radii of micrometers. This is the regime where the planetary analogy is physically most defensible.

5. **The planetary analogy breaks catastrophically at the two-body limit.** Adding a second electron destroys the analogy: electron-electron repulsion (electromagnetism allows repulsion; gravity does not) requires quantum mechanics to produce stable multi-electron atoms. The periodic table depends on this repulsion. There is no solar-system equivalent.

6. **A classical electron orbiting a nucleus would spiral in and collide in roughly 10^-11 seconds.** Accelerating charges radiate energy (Maxwell's equations). Quantum mechanics prevents this, but the prevention mechanism has no counterpart in celestial mechanics. The two systems are stable for fundamentally different reasons.

7. **Galaxy rotation curves do not follow Keplerian predictions.** Stars at large galactic radii orbit faster than they would if the galaxy were a scaled-up solar system. This is the dark matter problem. Including "galaxy" in a comparison that assumes inverse-square Keplerian structure imports a known empirical violation.

8. **The most developed formal version of the self-similarity claim (Oldershaw's SSCM) has been published in peer-reviewed venues since 1987 and has not generated uptake.** Its dark matter predictions have not been confirmed. The critical reception appears to be marginalization rather than explicit refutation.

9. **Stellar remnants do not carry macroscopic electric charge in any relevant sense.** Neutron stars are composed mostly of neutrons but also contain protons and electrons in equilibrium and carry intense magnetic fields. Astrophysical black holes are expected to be electrically neutral due to rapid charge neutralization by surrounding plasma. The proton/neutron analogy has no footing here.

---

## What remains genuinely uncertain

1. **Whether the n_match calculation produces a physically significant quantum number.** The experiment design specifies: calculate the value of n at which the hydrogen orbital ratio would equal the Earth-Sun ratio (n = sqrt(R_solar * r_p / a_0)), then ask whether that n has independent physical significance in hydrogen spectroscopy that predates this comparison. The pipeline has not run this calculation. The answer is not known from the files read.

2. **The exact boundary of the quantum-to-classical transition in Rydberg systems.** The correspondence principle says quantum and classical mechanics converge at high n, but the precise regime where the atom-solar-system analogy is physically accurate (not merely pedagogically convenient) is an active research area.

3. **Whether the absence of mainstream refutation of Oldershaw's SSCM reflects disconfirmation or neglect.** The literature scan found no prominent refutation papers. This is ambiguous: it could mean the model is considered too fringe to rebut formally, or it could mean no one has tried hard enough to falsify it. The dark matter predictions being unconfirmed is a more concrete negative data point.

4. **The SO(4) symmetry connection and whether it extends beyond the two-body case.** There is recent mathematical physics work on the Kepler problem and higher symmetry groups. Whether this has any bearing on the original intuition is not resolved by this pipeline.

---

## The next concrete action

Calculate n_match using the numbers already in the pipeline.

The formula is: n_match = sqrt(R_solar * r_p / a_0), where R_solar = 1.50e11 m / 6.957e8 m (approximately 215.6), r_p = 8.5e-16 m, and a_0 = 5.29e-11 m.

Compute this number. Then look up whether that value of n has any prior physical significance in hydrogen that is documented in a source you can cite and that was established before you ran this calculation. Spectroscopic series limits (Lyman series limit is n going to infinity from n=1; Balmer from n=2; Paschen from n=3), ionization thresholds, and Rydberg-regime definitions are the natural candidates to check.

If n_match is a small integer with prior significance, that is worth noting. If it is a large arbitrary number, that confirms the red team's prediction that the ratio is a free parameter. Either outcome is informative and the calculation takes under 10 minutes with a calculator.

Do not skip this because the ratio mismatch at n=1 already "settles it." The n_match calculation is the one output the pipeline has not produced, and it is the one that could distinguish a genuine Rydberg-regime coincidence from pure noise.

---

## Honest meta-note

**Where to be most skeptical of this pipeline's output:**

The literature scout's output (02_literature.md) is the part that requires the most independent verification. The scout flagged its own uncertainty about Oldershaw's SSCM: it found no prominent refutation papers and could not determine from abstract-level summaries whether Oldershaw's specific scaling constants (Lambda ~5.2e17, D ~3.174) are correctly cited. The scout also acknowledged it may have missed fringe or speculative physics literature on atom-galaxy analogies, particularly pre-1930 historical literature and recent arXiv preprints. Do not treat the absence of counter-evidence as confirmation that none exists.

The ratio numbers in the literature scan (Bohr radius ~52.9 pm, proton radius ~0.85 fm, Earth-Sun ~1.50e11 m, solar radius ~6.957e8 m) are drawn from standard references and are almost certainly correct in direction and order of magnitude. The arithmetic (ratio ~62,000 vs ~215) should be independently verified before you treat it as a settled result. This is a 10-minute calculation.

The red team's strongest objection - that claim 1 is "already falsified" - is based on those same numbers. If you verify the arithmetic and confirm the factor-of-290 discrepancy, the red team's conclusion stands. But the red team is making a logical argument from the literature scout's numbers, not from independent evidence. The chain is: scout reports numbers, red team argues from those numbers. If the numbers are wrong, the red team's conclusion changes. Own the calculation.

The experiment designer did good work identifying the n_match calculation as the genuinely novel test. However, the experiment design document frames this as a discriminating test between the hypothesis and the alternative explanation, which oversells it slightly - finding a large n that matches the solar-system ratio would confirm the red team's free-parameter objection, not the hypothesis. The framing in 04_experiment.md is accurate; just be aware that the experiment is designed to close a question, not to find support for claim 1 as originally stated.

This pipeline cannot check whether the SO(4) symmetry connection has been extended in recent mathematical physics beyond what the scout found. It cannot check recent arXiv literature on fractal cosmology. It cannot evaluate Oldershaw's actual calculations - only their reception. These are honest gaps.
