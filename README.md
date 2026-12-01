# Kurkov's binary Stirling row edge and extensions of Ehrenborg–Steingrímsson and Erlbacher

**Authors:** Haobo Ma, Wenlin Zhang

We prove Kurkov's row-edge conjecture in OEIS A358612, revision 52, FORMULA, first conjectured formula, for every nonnegative row index, and give a polynomial refinement of Ehrenborg and Steingrímsson's excedance formulas (2000, Lemma 6.2, Theorem 6.3 and Proposition 6.5) extending the binary-product consequences in Erlbacher's note (July 2026, Section 2 and Theorem 3.1). The last entry is A284005(n)/(1+wt(n))!, where wt is binary weight. A dyadic block formula gives integral positive support and identifies the complete row with a rising-factorial expansion of the polynomials in A373183. This proves the signed factorial companion in A358612, two Stirling-basis identities in A373183, and the conjectured identity in MathOverflow question 483753. We also prove the lower-bit and binomial identities in A284005 and A341392, rederive the known Boolean transform of excedance counts, and characterize equality in a sharp lower bound. The printed unrestricted suffix identities fail; corrected statements hold for 0<=q<2^m, with a nonzero prefix in the generalized initial-factorial version.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24446052](https://doi.org/10.5281/zenodo.24446052)
- Concept DOI: [https://doi.org/10.5281/zenodo.24446051](https://doi.org/10.5281/zenodo.24446051)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [kurkov-binary-stirling-row-edge](https://mathesis-omega-research.apps.chrono-ai.fun/papers/kurkov-binary-stirling-row-edge?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Kurkov's binary Stirling row edge and extensions of Ehrenborg–Steingrímsson and Erlbacher. Mathesis, version 2. https://doi.org/10.5281/zenodo.24446052

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Corollary (s10) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Corollary (s11) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Corollary (s12) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Theorem (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Corollary (s7) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Corollary (s8) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |
| Corollary (s9) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/47f05ad67b37a0f7cbc4673c33bb17fb7c1e78fb/D5/S1/Recurrence/Parity/DyadicExtendedStirlingEdge.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
