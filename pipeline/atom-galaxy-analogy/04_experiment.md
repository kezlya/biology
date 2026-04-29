# Experiment design

## Discriminating prediction

The hypothesis (in its claim 1 form) says that nature reuses the same structural ratio across scales - specifically, that the ratio (orbital radius / central-body radius) is approximately preserved between the hydrogen atom and the Earth-Sun system.

The leading alternative explanation (from 03_red_team.md) is that the visual similarity is a product of pedagogy: Bohr designed his diagram to look like a solar system because that was the available conceptual vocabulary in 1913, and the two systems have no quantitative structural correspondence.

These two explanations make different predictions about what happens as you vary the quantum number n in the hydrogen atom:

- **Hypothesis prediction:** if structural self-similarity is real, the ratio (electron orbital radius / proton radius) should match the ratio (Earth-Sun distance / Sun radius) at some physically meaningful atomic scale - either the ground state (n=1) or a scale with independent significance (e.g., the Bohr correspondence-principle limit, or the most probable radial distance in the ground state wavefunction).
- **Alternative explanation prediction:** the ratio match (if it occurs at all) will only occur at an arbitrary value of n with no independent physical significance - you can always find a matching n if you are free to choose it, which means the "match" is not evidence of anything.

The discriminating test is therefore: calculate the ratio at n=1 (the ground state, the most natural canonical choice), check whether it matches the solar-system ratio, and then - critically - calculate the value of n at which the ratio would match, and ask whether that n has any independent physical meaning that was not chosen to make the comparison work.

If the ratio matches at n=1 without any adjustment, the hypothesis survives this test. If the ratio does not match at n=1 but matches at some large n, the question is whether that n is independently motivated. If the ratio matches only at an n you choose specifically to make it match, the alternative explanation wins: you found a free parameter and tuned it.

This is a discriminating prediction because the alternative explanation specifically predicts that any apparent match requires free-parameter tuning, while the hypothesis requires no such tuning if structural self-similarity is real.

**Note on claims 3 and 4:** The red team is correct that these claims cannot currently be tested in a discriminating way. Claim 3 (stellar remnants map onto proton/neutron) is category-incoherent as stated - no experiment can distinguish "the analogy is real" from "you redefined terms until they matched." Claim 4 (general self-similarity across all scales) is unfalsifiable as stated because no quantitative threshold for "matching" is defined and no mechanism is proposed. This experiment addresses only claim 1, which is the only claim with a specific, pre-existing numerical prediction.

---

## Minimum viable test

A calculation, using publicly available constants. No equipment needed. Steps:

**Step 1: Confirm the ratio calculation from 02_literature.md independently.**

Retrieve the following values from standard references (Wikipedia, NIST, or any physics textbook):
- Bohr radius for hydrogen ground state (n=1): a_0 approximately 5.29e-11 m
- Proton charge radius: r_p approximately 8.5e-16 m
- Earth-Sun mean orbital distance: d approximately 1.50e11 m
- Solar radius: R_sun approximately 6.957e8 m

Calculate:
- R_atom = a_0 / r_p (ratio at n=1)
- R_solar = d / R_sun

**Step 2: Check the n=1 ratio against the solar-system ratio.**

Divide R_atom by R_solar. If the result is close to 1 (within, say, a factor of 2), the ratios match. If it is far from 1, they do not.

**Step 3: Find the value of n at which the ratios would match.**

The Bohr model gives electron orbital radius as r_n = n^2 * a_0. So R_atom(n) = (n^2 * a_0) / r_p. Set this equal to R_solar and solve for n. Calculate n = sqrt(R_solar * r_p / a_0). This gives the quantum number at which the atom's ratio would equal the solar-system ratio.

**Step 4: Assess whether that n is independently motivated.**

Look up what n_match corresponds to physically. Is it:
- n=1 (ground state - the canonical canonical choice)?
- A small integer with known spectroscopic significance (n=2 is the first excited state, etc.)?
- A Rydberg-regime number (n in the hundreds or thousands) where the electron wavefunction approximates a classical orbit by the correspondence principle?
- An arbitrary large number with no prior physical significance?

If n_match is physically significant for a reason unrelated to making this comparison work, that is some evidence for the hypothesis. If it is arbitrary, that is evidence for the alternative.

**Step 5 (optional extension): Repeat for Mars and Jupiter orbits instead of Earth.**

If the hypothesis is that the solar-system ratio specifically matches, then Earth's orbit is the natural choice. If the hypothesis is that any planet's orbit matches some atomic state, you have a free parameter (which planet). Testing multiple planets makes it harder to cherry-pick.

The entire calculation requires only a calculator and Wikipedia. Estimated time: 30-60 minutes.

---

## What counts as a positive result

"If I see X, the prediction holds."

The ratio R_atom at n=1 (approximately 62,000 per 02_literature.md) is within a factor of 2 of R_solar (approximately 215).

The factor-of-2 threshold is generous; exact scale invariance would predict a ratio of 1. A factor of 2 allows for measurement uncertainty and the difference between mean orbital distance and semi-major axis. A factor of 290 (the currently known discrepancy) is not a positive result under any reasonable definition.

Alternatively: n_match turns out to be a small integer (say, n <= 10) that has independent spectroscopic or physical significance in hydrogen (the Lyman, Balmer, or Paschen series limits, for example), and this significance was established before anyone ran this comparison.

---

## What counts as a negative result

"If I see Y, the prediction fails."

The ratio R_atom at n=1 differs from R_solar by more than a factor of 2 (i.e., the ratio of ratios is less than 0.5 or greater than 2).

This is in fact the result the literature scan already reports: R_atom approximately 62,000, R_solar approximately 215, ratio of ratios approximately 290. You should reproduce this calculation yourself to own the result rather than trusting the pipeline's summary.

Additionally: n_match is a large number (say, n > 100) with no prior physical significance - meaning the only reason to care about that n is that it was chosen to make the comparison work. This would confirm the red team's prediction that the ratio is a free parameter.

---

## What would be ambiguous and why

**Ambiguity 1: Which atomic radius to use.**
The Bohr radius is the n=1 radius in the Bohr model, which is the wrong model. The correct quantum mechanical quantity is the expectation value of r in the ground-state wavefunction, which is 1.5 * a_0, not a_0. This changes the ratio by 50 percent. If you find a "match" using one definition and not the other, the result is ambiguous: you chose the definition that gave you the answer you wanted.

Pre-empt this by committing in advance to using a_0 as the atomic radius (it is the standard reference quantity, even if it is not the exact QM expectation value), and report what the result would be using 1.5 * a_0 as well. Both results should be disclosed.

**Ambiguity 2: Which planet to use for the solar-system side.**
The ratio R_solar depends on which planet you pick. Earth gives approximately 215. Jupiter gives approximately 1100. Mars gives approximately 340. If you are free to choose the planet after seeing the atomic ratio, you can always find a planet that is closer to the atomic ratio. This selection effect would make any apparent "match" meaningless.

Pre-empt this by committing to Earth before running the calculation, because the raw idea specifically mentions Earth's orbital distance and the Sun.

**Ambiguity 3: Whether a "close match" for n_match is meaningful.**
If n_match is, say, n=17, you might be tempted to note that n=17 is in the optical Rydberg series and declare this significant. But Rydberg series span all integers, so any integer n is "in" some series. The question is whether n=17 was predicted to matter before the calculation, or discovered to matter after. If discovered after, it is an artifact of the free parameter.

**Ambiguity 4: The proton radius measurement has meaningful uncertainty.**
The proton radius puzzle (the discrepancy between muonic hydrogen and electron scattering measurements, recently resolved near r_p approximately 8.41 fm) means the exact ratio depends on which proton radius measurement you use. This changes R_atom by a few percent - not enough to rescue a factor-of-290 discrepancy, but worth noting. Do not use this as an escape hatch.

**Ambiguity 5: The calculation confirming the known result.**
If the literature scan is correct that R_atom approximately 62,000 and R_solar approximately 215, then reproducing this calculation is not an experiment with an uncertain outcome - it is a verification of an already-known negative result. This is still worth doing, because owning the arithmetic is more epistemically valuable than trusting a summary, but you should be aware that you are not discovering anything new. The experiment's real value is the n_match calculation (Step 3), which the pipeline has not performed and which produces a testable number.

---

## Pre-registration commitments

Before running the calculation, commit to the following in writing (write them down before opening a calculator):

1. **Atomic radius definition:** I will use the Bohr radius a_0 as the electron orbital radius, and the CODATA proton charge radius as the nuclear radius. I will not switch to a different definition of atomic radius if the result does not match.

2. **Solar-system comparison point:** I will use Earth's mean orbital distance (semi-major axis) and the solar radius as the solar-system side of the comparison. I will not switch to a different planet after seeing the result.

3. **Match threshold:** I will consider the ratios to "match" only if they agree within a factor of 2 (ratio of ratios between 0.5 and 2). I will not expand this threshold after seeing the result.

4. **n_match significance criterion:** I will consider n_match "physically significant" only if I can cite, from a source I have already read and that predates this calculation, a reason why that specific value of n matters in hydrogen spectroscopy or atomic physics. I will not search for a justification after computing n_match.

5. **Reporting:** I will report all four intermediate numbers (a_0, r_p, d, R_sun), both ratios, their ratio, and n_match, regardless of whether the result supports or contradicts the hypothesis.

6. **Stopping rule:** The calculation is deterministic. There is no sampling, so there is no stopping rule in the statistical sense. But I will not add additional comparisons (other planets, other atoms, other definitions) after seeing that the primary comparison fails, unless those additional comparisons were specified here before running the numbers.

---

## Cheaper proxies

The minimum viable test above requires about an hour of work and is essentially free. There are no cheaper proxies for a calculation. However, if you are not yet ready to run the numbers and want a faster orientation, here are two options:

**Proxy 1: Read the Vaia textbook problem directly.**
The literature scan cites a textbook problem (Essential University Physics, 2nd edition, Chapter 38, Problem 16) that performs this exact comparison. Reading the problem and its solution - rather than computing it yourself - would give you the result in 10 minutes. The cost is that you would not own the arithmetic and would have less confidence in your ability to identify errors. This is a weaker form of evidence.

**Proxy 2: Read the Bohr model Wikipedia article's section on failures.**
The article summarizes the ratio mismatch and the physical reasons the planetary analogy fails. This would give you the qualitative picture in 20 minutes. Again, the cost is that you are trusting a secondary source rather than running the comparison yourself, which means you cannot catch errors in that source's framing.

Both proxies confirm the negative result without giving you the n_match calculation, which is the only genuinely novel output of this experiment. If you run only the proxies, you will know that claim 1 fails at n=1 but will not know at what n (if any physically motivated one) the ratios would converge. That residual question is worth 30 minutes of arithmetic.
