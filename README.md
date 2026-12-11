# Disproof of Problem 11 on Minimal Symmetry Groups of Projective Superflows (`arXiv:1609.09842`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4731](https://img.shields.io/badge/unsolved--science-PR%20%234731-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4731)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990792.svg)](https://doi.org/10.5281/zenodo.24990792)
[![Verify Lean 4](https://github.com/sntntHb/superflow-symmetry-disproof-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/superflow-symmetry-disproof-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) disproof of **Section 8, Problem 11** (`source/main.tex`, lines 248–270) of G. Alkauskas, *Algebraic functions with Fermat property, eigenvalues of transfer operator and Riemann zeros, and other open problems* (`arXiv:1609.09842`, `FORM-20739`).

## Main Results

Problem 11 asks whether $\psi_n = \inf_{\Gamma} \lvert \Gamma \rvert / n! = 2$ for all $n \ge 3$, where the infimum ranges over finite subgroups $\Gamma \subset \mathrm{GL}(n, \mathbb{R})$ possessing a $\Gamma$-superflow. We prove the answer is **NO** in two complementary ways:

1. **Absolutely Irreducible Counterexample at $n = 4$ ($\psi_4^{\mathrm{irred}} \le 3/2 < 2$):**
   The finite subgroup $G_2 = C_3^2 \rtimes C_4 \hookrightarrow \mathrm{GL}(4, \mathbb{Z})$ of exact order $36$ preserves a positive-definite Gram matrix $B_4$, hence is conjugate into $\mathrm{O}(4)$, is **absolutely irreducible** over $\mathbb{C}$, and has a unique (up to scalar) $2$-homogeneous polynomial equivariant vector field $\mathbf{Q}(x_0, x_1, x_2, x_3) = (x_0^2 - 2x_0 x_1, x_1^2 - 2x_0 x_1, x_2^2 - 2x_2 x_3, x_3^2 - 2x_2 x_3)$.
2. **Universal Counterexample for All $n \ge 4$ ($\psi_n \le 12/n! < 2$):**
   The finite subgroup $H_n = D_3 \times C_2 \hookrightarrow \mathrm{GL}(n, \mathbb{Z})$ of exact order $12$ acts faithfully for all $n \ge 3$ and has a unique (up to scalar) $2$-homogeneous polynomial equivariant vector field

$$
\mathbf{Q}_n(x_0, x_1, \dots, x_{n-1}) = (x_0^2 - 2x_0 x_1, x_1^2 - 2x_0 x_1, 0, \dots, 0),
$$

giving $\psi_n \le 12/n! < 2$ for every $n \ge 4$ and $\lim_{n \to \infty} \psi_n = 0$.
3. **Additional Computational Witness ($n = 5$):**
   In `verify_all.py`, we also verify primitive, absolutely irreducible $S_5$ acting on the Specht module $V_{(3,2)} \subset \mathrm{GL}(5, \mathbb{Z})$ of order $120 = 5!$, giving $\psi_5^{\mathrm{irred}} \le 1 < 2$.

*Scope note:* Completely disjoint from Section 2 (partition power-product signs, open PR `#2356`).

## Files

- [`SuperflowDisproof.lean`](SuperflowDisproof.lean) — 2,671-line standalone pure Lean 4 (`Init`-only) formalization (17 exported theorems audited to standard axioms only).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier (hygiene, Lean compilation, axiom audit, and exact rational RREF checks).
- [`REPORT.md`](REPORT.md) — complete technical report.

## Verification

```bash
python verify_all.py
```

Requires Lean 4 `v4.36.0` (or `LEAN_EXE` pointing to `lean`) and Python 3.10+.
