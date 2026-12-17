# FORM-20586 Part 2: Resolution of Problem 2.4 (Invertibility of Infinite Totally Positive Matrices)

[![Verify Lean 4](https://github.com/sntntHb/infinite-tp-invertibility-p24-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/infinite-tp-invertibility-p24-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311534.svg)](https://doi.org/10.5281/zenodo.25311534)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234982-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4982)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization and independent Python verification resolving **Problem 2.4** of:

> Karlheinz Gröchenig, *Infinite totally positive matrices: some open problems*, *Acta Scientiarum Mathematicarum* (August 2026), DOI: `10.1007/s44146-026-00264-3`.

This work is strictly disjoint from Question (9) (variation-diminishing Beurling density bounds) and Problem 4.12 (zero counts in shift-invariant spaces).

## Target Open Problem (Problem 2.4)

In Section 2 (p. 3), Gröchenig recalls the de Boor–Friedland–Pinkus surjectivity theorem (Theorem 2.2: if a bounded infinite totally positive matrix $A$ on $`\ell^\infty`$ contains a uniformly alternating vector in its range, then $A$ is surjective onto $`\ell^\infty`$), notes via Example 2.3 that surjectivity does not imply injectivity, and poses:

> **Problem 2.4 (Invertibility of infinite totally positive matrices).** Find additional conditions to ensure that a surjective totally positive matrix is also one-to-one. Sharpen Theorem 2.2 to determine sufficient and efficient conditions for the invertibility of an infinite totally positive matrix.

## Main Results

1. **Boundary-Flux Dual Surjectivity Injectivity Theorem (`boundary_flux_injective`):**
   If an infinite matrix $A$ on $`\mathbb{Z} \times \mathbb{Z}`$ has bounded columns ($`\sup_k \sum_j |A_{j,k}| \le C_c`$), finite boundary flux
   $$\Phi(A; N, M) = \sum_{|j| \le N} \sum_{N < |k| \le M} |A_{j,k}| + \sum_{N < |j| \le M} \sum_{|k| \le N} |A_{j,k}| \le F,$$
   and surjective transpose $`A^T`$ onto $`\{-1, 1\}^{\mathbb{Z}}`$ (in particular onto $`\ell^\infty(\mathbb{Z})`$), then $A$ is **injective (one-to-one)** on $`\ell^\infty(\mathbb{Z})`$.

2. **Banded and First-Moment Off-Diagonal Decay Criteria (`banded_imp_finite_boundary_flux`, `first_moment_imp_finite_boundary_flux`):**
   - Every banded matrix of width $w$ with bounded rows ($`C_r`$) and columns ($`C_c`$) satisfies $`\Phi(A; N, M) \le 2w(C_r + C_c)`$.
   - Every matrix with finite first-moment off-diagonal decay $`\sum_{d \ge 1} d \cdot \sup_{|j-k|=d} |A_{j,k}| \le M_1`$ (covering all Pólya frequency collocation matrices with bounded jitter and all polynomial-decay kernels $`|A_{j,k}| \le C(1 + |j-k|)^{-s}`$ with $s > 2$) satisfies $`\Phi(A; N, M) \le 4 M_1`$.

3. **Complete Dual Invertibility Theorems & Symmetric Corollary (`problem24_flux_invertibility`, `problem24_dual_section_tp_invertibility`, `problem24_symmetric_tp_invertibility`, `problem24_banded_invertibility`, `problem24_first_moment_invertibility`, `problem24_converse_alternating`):**
   - Combined with de Boor's finite lemma (`finite_de_boor_inverse_bound`, Theorem 1.4) and the finite-section diagonal-extraction bridge (`finite_section_tp_surjective`), dual alternating conditions on $A$ and $`A^T`$ imply that **both** $A$ and $`A^T`$ are bijective (invertible) on $`\ell^\infty(\mathbb{Z})`$ with explicit quantitative inverse bounds $`\|A^{-1}\|_{\infty \to \infty} \le M_1 / \delta_1`$ and $`\|(A^T)^{-1}\|_{\infty \to \infty} \le M_2 / \delta_2`$.
   - For **symmetric** infinite totally positive matrices ($`A = A^T`$) with finite boundary flux, the **primal** condition alone is sufficient for invertibility.
   - Conversely, surjectivity of $A$ and $`A^T`$ on $`\ell^\infty(\mathbb{Z})`$ forces uniformly alternating vectors in both ranges.

4. **Sharpness Obstructions (`example23_surjective_not_injective`, `example23_isInfTP`, `bidiagZ_obstruction`, `bidiagZ_isInfTP`):**
   - Both Gröchenig's Example 2.3 and the piecewise bidiagonal matrix $`B_{j,k}`$ ($`(Bz)_j = z_j + 2 z_{j+1}`$ for $`j \ge 0`$, $`2 z_{j-1} + z_j`$ for $j < 0$) are proved infinite totally positive (`IsInfTP`), banded of width $1$, and fail injectivity with nontrivial $`\ell^1(\mathbb{Z})`$-kernels even when every diagonal entry is $1 > 0$ (no zero rows or columns), while their transposes fail the dual uniformly alternating condition.

## Files

- `InfiniteTPInvertibility.lean`: Complete standalone Lean 4 (`v4.36.0`, `Init`-only) formalization (4,967 lines).
- `lean-toolchain`: `leanprover/lean4:v4.36.0`.
- `verify_all.py`: Independent exact-arithmetic Python 3 stdlib verification suite.
- `REPORT.md`: Technical report with full proofs, axiom audit, and literature verification.

## Verification

```bash
lean InfiniteTPInvertibility.lean
python3 verify_all.py
```
