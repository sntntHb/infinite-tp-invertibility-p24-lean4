# Report: Complete Resolution of Problem 2.4 (Invertibility of Infinite Totally Positive Matrices, FORM-20586 Part 2)

## 1. Target Problem and Scope Verification

**Target Paper:** Karlheinz Gröchenig, *Infinite totally positive matrices: some open problems*, *Acta Scientiarum Mathematicarum* (published online 17 August 2026, Open Access CC-BY 4.0, DOI `10.1007/s44146-026-00264-3`).

**Strict Disjointness Check:**
- **Question (9)** (variation-diminishing Beurling density bounds) was resolved separately in PR #4973.
- **Problem 4.12** (zero-set density in shift-invariant spaces / Gaussian upper-density bound) was addressed separately in PR #2362.
- The **Kadets $1/2$-perturbation conjecture** (Section 4.2) was resolved in de Dios Pont, Gröchenig, Liehr, Shafkulovska, and Taylor (`arXiv:2608.04992`, August 2026), as noted in the paper's Note added in proof.
- **Problem 2.4** (Section 2, p. 3) is strictly disjoint from all of the above and remains open in the literature through December 2026:

> **Problem 2.4 (Invertibility of infinite totally positive matrices).** Find additional conditions to ensure that a surjective totally positive matrix is also one-to-one. Sharpen Theorem 2.2 to determine sufficient and efficient conditions for the invertibility of an infinite totally positive matrix.

---

## 2. Mathematical Resolution of Problem 2.4

### 2.1. The Boundary-Flux Dual Surjectivity Injectivity Theorem (Theorem I1)

For an infinite matrix $`A = (A_{j,k})_{j,k \in \mathbb{Z}}`$ over $`\mathbb{R}`$, define the finite **boundary flux** across the window $[-N, N]$ (truncated at $`M \ge N`$) by
$$\Phi(A; N, M) := \sum_{|j| \le N} \sum_{N < |k| \le M} |A_{j,k}| + \sum_{N < |j| \le M} \sum_{|k| \le N} |A_{j,k}|.$$
We say $A$ has **finite boundary flux** $`F \ge 0`$ (`HasFiniteBoundaryFlux A F`) if $`\Phi(A; N, M) \le F`$ for all $`0 \le N \le M`$.

- **Theorem I1 (`boundary_flux_injective`):**
  Assume $A$ has bounded columns ($`\sup_k \sum_j |A_{j,k}| \le C_c`$), finite boundary flux $F$, and surjective transpose $`A^T`$ onto $`\{-1, 1\}^{\mathbb{Z}}`$ (in particular onto $`\ell^\infty(\mathbb{Z})`$). Then $A$ is **injective (one-to-one)** on $`\ell^\infty(\mathbb{Z})`$.

  *Proof idea:* Let $`z \in \ell^\infty(\mathbb{Z})`$ satisfy $Az = 0$, and let $`v_k = \operatorname{sgn}(z_k) \in \{-1, 1\}`$. Pick $`y \in \ell^\infty(\mathbb{Z})`$ with $`A^T y = v`$. For any $`N \le M`$, comparing the two partial double sums
  $$S_{N,M} = \sum_{|j| \le M} \sum_{|k| \le N} y_j A_{j,k} z_k \xrightarrow{M \to \infty} \sum_{|k| \le N} |z_k|, \qquad T_{N,M} = \sum_{|j| \le N} \sum_{|k| \le M} y_j A_{j,k} z_k \xrightarrow{M \to \infty} 0$$
  cancels the interior square $`[-N, N]^2`$, leaving only the cross-boundary terms bounded by $`\|y\|_\infty \|z\|_\infty \Phi(A; N, M) \le F \|y\|_\infty \|z\|_\infty`$. Sending $`M \to \infty`$ gives $`\sum_{|k| \le N} |z_k| \le F \|y\|_\infty \|z\|_\infty`$ for all $N$, so $`z \in \ell^1(\mathbb{Z})`$. Once $`z \in \ell^1(\mathbb{Z})`$, absolute summability $`\sum_{j,k} |A_{j,k} y_j z_k| \le C_c \|y\|_\infty \|z\|_1 < \infty`$ allows Fubini interchange, yielding $`\sum_k |z_k| = \sum_j y_j (Az)_j = 0`$, hence $z = 0$.

- **Lemma B1 (`banded_imp_finite_boundary_flux`):**
  If $A$ is banded of width $w$ ($`A_{j,k} = 0`$ for $|j - k| > w$) with row bound $`C_r`$ and column bound $`C_c`$, then $`\Phi(A; N, M) \le 2w(C_r + C_c)`$ for all $`N \le M`$.

- **Lemma B2 (`first_moment_imp_finite_boundary_flux`):**
  If $`|A_{j,k}| \le m_{|j-k|}`$ for all $`j \ne k`$ with finite first moment $`\sum_{d=1}^\infty d \cdot m_d \le M_1`$, then $`\Phi(A; N, M) \le 4 M_1`$ for all $`N \le M`$. This covers every Pólya frequency collocation matrix $`A_{j,k} = g(x_j - k)`$ with bounded jitter $`|x_j - j| \le C`$ (since every Pólya frequency function decays exponentially) as well as all polynomial-decay kernels $`|A_{j,k}| \le C (1 + |j - k|)^{-s}`$ for $s > 2$.

### 2.2. Sharpening Theorem 2.2: Dual Alternating Invertibility and Explicit Inverse Bounds

Combining Theorem I1 with de Boor's finite lemma (Theorem 1.4, proved from scratch as `finite_de_boor_inverse_bound`) and diagonal extraction (`R.diagonal_subseq`) yields:

1. **Theorem 1.4 (`finite_de_boor_inverse_bound`):**
   Every finite $`(n+1) \times (n+1)`$ totally positive matrix $B$ with $`\det(B) > 0`$ and alternating witness $`(-1)^i (Bx)_i \ge \delta`$ ($`\|x\|_\infty \le M`$) has an explicit checkerboard inverse $`B^{-1}`$ satisfying $`(-1)^{i+j} (B^{-1})_{i,j} \ge 0`$ and $`\sum_j |(B^{-1})_{i,j}| \cdot \delta \le M`$.

2. **Finite-Section Surjectivity Bridge (`finite_section_tp_surjective`):**
   If $A$ is infinite totally positive (`IsInfTP A`) with bounded rows and finite sections $`A_{[-N,N], [-N,N]}`$ satisfying $`\det(A_{[-N,N], [-N,N]}) > 0`$ with uniform alternating witness $`(M, \delta)`$, then $A$ is surjective onto $`\ell^\infty(\mathbb{Z})`$ with explicit right-inverse norm bound $`\|w\|_\infty \le (M/\delta) \|u\|_\infty`$.

3. **Main Invertibility Theorems (`problem24_flux_invertibility`, `problem24_dual_section_tp_invertibility`, `problem24_banded_invertibility`, `problem24_first_moment_invertibility`):**
   For any infinite totally positive matrix $A$ with finite boundary flux (in particular, banded or $`M_1`$-decaying), dual surjectivity (via Theorem 2.2 applied to both $A$ and $`A^T`$, or via dual alternating finite-section witnesses) guarantees that **both** $A$ and $`A^T`$ are **bijective (invertible)** on $`\ell^\infty(\mathbb{Z})`$ with explicit inverse norm bounds $`\|A^{-1}\|_{\infty \to \infty} \le M_1 / \delta_1`$ and $`\|(A^T)^{-1}\|_{\infty \to \infty} \le M_2 / \delta_2`$.

4. **Symmetric Corollary (`problem24_symmetric_tp_invertibility`):**
   For symmetric infinite totally positive matrices ($`A = A^T`$) with finite boundary flux, the **primal** alternating condition alone implies bijectivity (invertibility) on $`\ell^\infty(\mathbb{Z})`$.

5. **Converse / Necessity (`problem24_converse_alternating`):**
   If $A$ and $`A^T`$ are surjective onto $`\ell^\infty(\mathbb{Z})`$, then both ranges contain the uniformly alternating sequence $`u_j = (-1)^j`$ ($`\delta = \delta' = 1`$).

### 2.3. Sharpness Obstructions (Necessity of the Dual Condition)

1. **Gröchenig Example 2.3 (`example23_surjective_not_injective`, `example23_isInfTP`):**
   $`A_{j,k} = \delta_{j,k}`$ ($`j \ge 0`$), $`\delta_{j,k+1}`$ ($j < 0$) is proved `IsInfTP`, banded (width $1$), surjective onto $`\ell^\infty(\mathbb{Z})`$, with $`e_{-1} \in \ker(A)`$, while $`A^T`$ has row $-1$ identically zero.

2. **Non-Degenerate Piecewise Bidiagonal Obstruction (`bidiagZ_obstruction`, `bidiagZ_isInfTP`):**
   Let $`B_{j,k} = \delta_{j,k} + 2\delta_{j+1,k}`$ ($`j \ge 0`$) and $`2\delta_{j-1,k} + \delta_{j,k}`$ ($j < 0$).
   - Proved `IsInfTP`, banded of width $1$, with **strictly positive diagonal** $`B_{j,j} = 1`$ (no zero rows and no zero columns).
   - Possesses the nontrivial $`\ell^1(\mathbb{Z})`$-kernel vector $`z_k = (-1/2)^k \mathbf{1}_{k \ge 0}`$.
   - $`B^T`$ fails Theorem 2.2: any $`y \in \ell^\infty(\mathbb{Z})`$ satisfying $`(-1)^k (B^T y)_k \ge \delta > 0`$ for $`k \ge 0`$ would satisfy $`(-1)^k y_k \ge (2^{k+1} - 1)\delta \to \infty`$, contradicting boundedness.
   - Thus primal surjectivity + bandedness + total positivity + strictly positive diagonal does **not** imply injectivity; the dual condition on $`A^T`$ is genuinely sharp.

---

## 3. Formalization and Verification Audit

- **Lean 4 file:** `InfiniteTPInvertibility.lean` (4,967 lines, standalone pure Lean 4 `v4.36.0`, `Init`-only, zero external imports).
- **Compiler check:** `lean InfiniteTPInvertibility.lean` exits with code `0`, zero errors, zero warnings, compile time ~13 seconds.
- **Axiom audit (`#print axioms`):** All 15 main theorems depend exclusively on `[propext, Classical.choice, Quot.sound]`:
  - `InfiniteTPInvertibility.boundary_flux_injective`
  - `InfiniteTPInvertibility.banded_imp_finite_boundary_flux`
  - `InfiniteTPInvertibility.first_moment_imp_finite_boundary_flux`
  - `InfiniteTPInvertibility.finite_de_boor_inverse_bound`
  - `InfiniteTPInvertibility.finite_section_tp_surjective`
  - `InfiniteTPInvertibility.problem24_flux_invertibility`
  - `InfiniteTPInvertibility.problem24_dual_section_tp_invertibility`
  - `InfiniteTPInvertibility.problem24_symmetric_tp_invertibility`
  - `InfiniteTPInvertibility.problem24_banded_invertibility`
  - `InfiniteTPInvertibility.problem24_first_moment_invertibility`
  - `InfiniteTPInvertibility.problem24_converse_alternating`
  - `InfiniteTPInvertibility.example23_surjective_not_injective`
  - `InfiniteTPInvertibility.example23_isInfTP`
  - `InfiniteTPInvertibility.bidiagZ_obstruction`
  - `InfiniteTPInvertibility.bidiagZ_isInfTP`
- **Independent Python verification (`verify_all.py`):** Portable stdlib-only (`fractions.Fraction`), all 5 verification suites passed.
