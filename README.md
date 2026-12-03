# The finiteness property for pairs of 3×3 sign matrices

**Kamran Turkoglu and Claude (Anthropic)** · preprint, December 2026 · [`jsr_sign3_v3.pdf`](jsr_sign3_v3.pdf)

> **Status.** This is a computer-assisted result that has **not been peer reviewed** and is **not a formal proof**.
> Read the [limitations](#what-is-not-established) before relying on it.

## The problem

The *joint spectral radius* (JSR) of a finite set of matrices Σ is the maximal asymptotic growth rate of products of its elements,

    ρ̂(Σ) = lim_{k→∞} max { ‖M₁ ⋯ M_k‖^{1/k} : M_i ∈ Σ }.

A discrete-time switched linear system is stable under arbitrary switching exactly when the JSR of its matrices is less than one.

Σ has the *finiteness property* if some finite product attains this rate, that is, ρ̂(Σ) = ρ(w)^{1/|w|} for a word w. The property makes the JSR exactly computable. Lagarias and Wang [9] conjectured that it always holds; Bousch and Mairesse [3] showed that it does not, and the known counterexamples [2, 7] involve an irrational parameter. For **rational** matrices the question is open. Jungers and Blondel [8] proved that it holds for all finite sets of rational matrices if and only if it holds for all **pairs of sign matrices** (entries in {−1, 0, 1}).

Known cases: pairs of 2×2 binary matrices [8], pairs of 2×2 sign matrices [4], pairs of 3×3 binary matrices [10].

**This work treats the next case: every pair of 3×3 sign matrices.**

## What was done

- The 3¹⁸ pairs fall into **1,028,487 classes** under a symmetry group of order 768 (similarity by signed permutations, transposition, sign changes, exchange of the two matrices). The count is confirmed by Burnside's lemma.
- For **every** class a certificate was obtained: a finite product giving the lower bound, and an invariant convex body or extremal norm giving the same upper bound.
- Maximizing products of length up to 2,839 occur.

| Certificate | Classes |
|---|---:|
| Elementary (nilpotent, rank ≤ 1, commuting, reducible) | 97,966 |
| Exact invariant polytope | 860,116 |
| Quadratic, path-complete and code norms | 63,688 |
| Rational invariant subspace | 3,972 |
| Polytope with ellipse, interval arithmetic | 2,162 |
| Infinite block codes, renewal norms, contact classes | 583 |
| **Total** | **1,028,487** |

## How it was solved

1. **Symmetry reduction** to one representative per class, and four elementary arguments that remove 97,966 classes.
2. **Finite certificates.** For most classes an invariant polytope [6] or a quadratic / path-complete norm [1] gives the upper bound with finitely many exact conditions.
3. **Infinite block codes.** When the rate is the spectral radius of one matrix X of the pair, no norm contracts the powers of X. The products Y·Xʲ are then treated for all j at once: finitely many are checked directly, and the tail is bounded by a spectral, periodic or arithmetic argument (in the spirit of the generator nodes of Möller and Reif [13]).
4. **Contact classes.** In a few classes a limit ellipse touches the boundary of the invariant body. For seven of them it is proved that no invariant polytope exists; the body is a polytope cut by an elliptic cylinder, and the tail is controlled by a Diophantine lower bound on the distance of nθ/π to the integers, which for large n rests on Matveev's bound for linear forms in logarithms [5, 11].
5. **Exactness.** Every deciding comparison is made in exact arithmetic (rationals and number fields) or rigorous ball arithmetic. Floating point is used only to propose candidates.

## How it was verified

| Level | Verification | Classes |
|---|---|---:|
| 1 | Growth bounds proved in the kernels of Lean 4 and Coq | 156,466 |
| 2 | Certificate rebuilt by a second program, accepted by a third that shares no code with it | 809,955 |
| 3 | Certificate from an instrumented search program, accepted by a separate exact verifier | 7,479 |
| 4 | Stored certificate, every condition checked again by a separate replay program | 458 |
| 5 | Elementary class, case recomputed by a second program | 54,004 |
| 6 | Stored certificate, separate replay of the finitely many initial conditions only | 125 |

## What is not established

- The main theorem is **not formally proved**: the proof assistants cover 15.2% of the classes, and only the statements listed in the paper.
- For **125 classes** the independent replay is partial.
- **57 classes** depend on a cited bound for linear forms in logarithms.
- The criteria for the infinite families and the verifier programs have **not been examined outside this work**, and all exact verifiers use the same ball-arithmetic library.
- A run of the level-2 verifier from empty storage with hashed inputs has not been made.
- The result concerns 3×3 sign pairs only. The reduction of [8] changes the dimension, so it does **not** imply the finiteness property for 3×3 rational matrices.

This repository currently holds the paper only. Certificates, verifiers and the Lean/Coq development are not yet published here.

## Use of generative AI

Claude, an AI system developed by Anthropic, generated the programs, the certificates, the formal development and the text under the direction of the first author. The first author takes responsibility for the content.

## How to cite

K. Turkoglu and Claude, *The finiteness property for pairs of 3×3 sign matrices*, preprint, 2026. https://github.com/kturkoglu0701/jsr-sign3-finiteness

```bibtex
@misc{TurkogluClaude2026sign3,
  author       = {Turkoglu, Kamran and {Claude}},
  title        = {The finiteness property for pairs of $3\times 3$ sign matrices},
  year         = {2026},
  note         = {Preprint, not peer reviewed},
  howpublished = {\url{https://github.com/kturkoglu0701/jsr-sign3-finiteness}}
}
```

## References

1. A. A. Ahmadi, R. M. Jungers, P. A. Parrilo, M. Roozbehani, Joint spectral radius and path-complete graph Lyapunov functions, *SIAM J. Control Optim.* 52 (2014), 687–717. doi:10.1137/110855272
2. V. D. Blondel, J. Theys, A. A. Vladimirov, An elementary counterexample to the finiteness conjecture, *SIAM J. Matrix Anal. Appl.* 24 (2003), 963–970. doi:10.1137/S0895479801397846
3. T. Bousch, J. Mairesse, Asymptotic height optimization for topical IFS, Tetris heaps, and the finiteness conjecture, *J. Amer. Math. Soc.* 15 (2002), 77–111. doi:10.1090/S0894-0347-01-00378-2
4. A. Cicone, N. Guglielmi, S. Serra-Capizzano, M. Zennaro, Finiteness property of pairs of 2×2 sign-matrices via real extremal polytope norms, *Linear Algebra Appl.* 432 (2010), 796–816. doi:10.1016/j.laa.2009.09.022
5. Y. Bugeaud, M. Mignotte, S. Siksek, Classical and modular approaches to exponential Diophantine equations. I. Fibonacci and Lucas perfect powers, *Ann. of Math. (2)* 163 (2006), 969–1018.
6. N. Guglielmi, V. Protasov, Exact computation of joint spectral characteristics of linear operators, *Found. Comput. Math.* 13 (2013), 37–97. doi:10.1007/s10208-012-9121-0
7. K. G. Hare, I. D. Morris, N. Sidorov, J. Theys, An explicit counterexample to the Lagarias–Wang finiteness conjecture, *Adv. Math.* 226 (2011), 4667–4701. doi:10.1016/j.aim.2010.12.012
8. R. M. Jungers, V. D. Blondel, On the finiteness property for rational matrices, *Linear Algebra Appl.* 428 (2008), 2283–2295. doi:10.1016/j.laa.2007.07.007
9. J. C. Lagarias, Y. Wang, The finiteness conjecture for the generalized spectral radius of a set of matrices, *Linear Algebra Appl.* 214 (1995), 17–42. doi:10.1016/0024-3795(93)00052-2
10. T. Mejstrik, The finiteness conjecture for 3×3 binary matrices, *Dolomites Res. Notes Approx.* 15 (2022), 24–38. doi:10.14658/PUPJ-DRNA-2022-5-3
11. E. M. Matveev, An explicit lower bound for a homogeneous rational linear form in the logarithms of algebraic numbers. II, *Izv. Math.* 64 (2000), 1217–1269. doi:10.1070/IM2000v064n06ABEH000314
12. T. Mejstrik, V. Yu. Protasov, Elliptic polytopes and invariant norms of linear operators, preprint, arXiv:2107.02610, 2021.
13. C. Möller, U. Reif, A tree-based approach to joint spectral radius determination, *Linear Algebra Appl.* 463 (2014), 154–170.

The full reference list is in the paper.
