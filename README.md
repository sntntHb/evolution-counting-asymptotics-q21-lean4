# FORM-20857: Complete Resolution of Question 21 (Counting Asymptotics for Evolution Algebras over Finite Fields)

[![unsolved-science PR #5023](https://img.shields.io/badge/unsolved--science-PR%20%235023-blue)](https://github.com/Okidoki9903/unsolved-science/pull/5023) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542681.svg)](https://doi.org/10.5281/zenodo.25542681)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20857-informational.svg)](https://github.com/Okidoki9903/unsolved-science)

This directory contains a complete, self-contained, machine-checked Lean 4 resolution of **Question 21 (`q:count`)** from I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"* (`arXiv:2610.22248`, October 2026).

## Main Result

Let $`K`$ be any finite field of cardinality $`q \ge 2`$, and let $`E_n(K)`$ denote the exact number of isomorphism classes of **all** (not necessarily perfect) $`n`$-dimensional evolution $`K`$-algebras. Then:

```math
E_n(K) \sim \frac{q^{n^2}}{n!\,(q - 1)^n} \qquad \text{as } n \to \infty.
```

In particular, while only a fraction $`\phi(1/q) = \prod_{k=1}^\infty (1 - q^{-k}) < 1`$ of all $`n`$-dimensional evolution $`\mathbb{F}_q`$-algebras are perfect (e.g., $`\phi(1/2) \approx 0.2888`$), the remaining non-perfect evolution algebras still almost all possess a unique natural basis (up to permutation and nonzero scaling) and trivial automorphism group.

## Files

- `lean-toolchain`: pins `leanprover/lean4:v4.36.0`.
- `EvolutionAsymptotics.lean`: standalone pure Lean 4 (`Init`-only, zero external imports, zero custom axioms) proof of `EvoAsymptotics.question21_asymptotic`.
- `verify_all.py`: portable standard-library-only verification script (static audit, Lean 4 compilation and axiom check, exhaustive exact enumeration over $`\mathbb{F}_2`$ for $`n = 1, 2, 3`$, and numerical verification of the finite-$`n`$ sandwich bounds).
- `REPORT.md`: detailed mathematical exposition and formalization summary.

## Verification

```bash
python verify_all.py
```

Expected output ends with `ALL CHECKS PASSED`.

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542681](https://doi.org/10.5281/zenodo.25542681)
- **Concept DOI (all versions):** [10.5281/zenodo.25542680](https://doi.org/10.5281/zenodo.25542680)
- **Zenodo Record:** https://zenodo.org/record/25542681
