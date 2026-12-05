---
title: "A claimed exotic four-sphere, by two routes"
date: 2026-12-05
summary: "OpenAI has posted six manuscripts and a Lean proof claiming the smooth four-dimensional Poincaré conjecture is false. The last open case of the Poincaré problem would then fail, and it would fail exactly where topology and smooth structure part ways. Here is what is claimed, the two independent arguments, and what has and hasn't been checked."
tags: [topology, four-manifolds, Poincaré conjecture, Lean]
---

**TL;DR.** On December 4, 2026, OpenAI added six manuscripts to its public [math release](https://github.com/openai/math)
claiming a smooth manifold that is homeomorphic to $S^4$ but not diffeomorphic to it: an **exotic four-sphere**. That
would disprove the smooth four-dimensional Poincaré conjecture, the one case of the Poincaré problem still open. The
release gives two independent arguments (one from Khovanov homology, one from gauge theory) and a Lean proof that
follows a third path. None of it has been refereed, and I haven't seen a public statement from topologists or the Lean
community yet. Treat it as a claim.

## Which Poincaré conjecture?

"Every closed $n$-manifold homotopy equivalent to $S^n$ is $S^n$" has been settled in every dimension, but the answer
depends on what "is" means.

- **Up to homeomorphism** it is true everywhere: Smale for $n \ge 5$ (1961), Freedman for $n = 4$ (1982), Perelman for
  $n = 3$ (2003).
- **Up to diffeomorphism** it fails in many dimensions: Milnor's exotic seven-spheres (1956) were the first case. In
  dimensions $5, 6$ and $12$, among others, it holds.
- **Smooth, $n = 4$** was the open case. Dimension four is the one where the tools of high-dimensional topology (the
  Whitney trick) fail, and where gauge theory has found exotic smooth structures on $\mathbb{R}^4$ and on many closed
  manifolds. But a homotopy four-sphere has no second homology, so Donaldson- and Seiberg–Witten-style invariants, which
  feed on the intersection form, had nothing to grab. Every candidate built so far, such as the Cappell–Shaneson
  spheres, which Akbulut and Gompf showed standard, turned out to be the ordinary $S^4$.

## Route 1: surfaces that don't cancel (Khovanov homology)

The lead paper, [*Exotic four-spheres detected by Khovanov homology*](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf),
follows a program proposed in 2009 by Freedman, Gompf, Morrison and Walker. The **skein lasagna module** of a
four-manifold (Morrison–Walker–Wedrich) is spanned by surfaces in it, modulo local relations that come from Khovanov
homology inside small balls. On the standard $S^4$ any surface misses a point, so it sits in one ball and evaluates to a
multiple of the empty surface: the module is one-dimensional.

The paper builds homotopy spheres $X_i$ from two satellite knots (glued in as "knot bars") and finds a torus in each
whose parallel pairs, $j$ copies of each orientation, are **linearly independent for every $j \ge 0$**. An
infinite-dimensional module can't be the module of $S^4$, so $X_i \not\cong S^4$. It also claims every handle
decomposition of $X_i$ needs both 1- and 3-handles, and that the punctured $X_i$ is an exotic four-ball that does not
embed in $S^4$. The paper is 175 pages and relies on a companion paper for its gluing theorem.

## Route 2: a negative Yamabe invariant (gauge theory)

The Yamabe invariant $Y(X)$ is the best total scalar curvature a unit-volume metric on $X$ can achieve, conformal class by
conformal class. For the round sphere, $Y(S^4) = 4 \cdot 3 \cdot \mathrm{vol}(S^4)^{1/2} = 12\sqrt{8\pi^2/3} = 8\sqrt6\,\pi$,
the largest value in dimension four. [*The exact Yamabe invariant of an exotic four-sphere*](https://github.com/openai/math/blob/main/preprints/The-exact-Yamabe-invariant-of-an-exotic-four-sphere-December-4-2026/paper.pdf)
claims a homotopy sphere with

$$Y(X) = -8\sqrt2\,\pi < 0.$$

A negative value means $X$ carries no metric of positive scalar curvature, while $S^4$ does, so the two can't be
diffeomorphic. The upper bound comes from a count of solutions to a nonabelian version of the monopole equations
(nonzero mod 3), which forces $\int (R_g^-)^2 > 128\pi^2$ for every metric. The lower bound comes from metrics that
copy a complete Kähler–Einstein metric of scalar curvature $-4$ and volume $8\pi^2$ on larger and larger regions;
$\sqrt{16 \cdot 8\pi^2} = 8\sqrt2\,\pi$. A companion paper turns the monopole count into an invariant that is
polynomial under connected sum and gets **infinitely many** distinct exotic four-spheres.

## What the Lean proof certifies

The [formal statement](https://github.com/openai/math/blob/main/lean/ComparatorChallenges/SmoothPoincare.lean) is
adapted from Mathlib's own formalization of the Poincaré conjecture: it says *not* every Hausdorff smooth 4-manifold
homotopy equivalent to $S^4$ is diffeomorphic to it. It uses only Mathlib definitions, so if the Comparator check passes,
the headline holds whatever happens inside the 300,000-plus lines behind it. The witness in the proof is shown
homeomorphic to the round sphere, so this isn't a trick with some pathological non-compact manifold.

Three cautions. The release's [notes on the formalization](https://github.com/openai/math/blob/main/lean/docs/381.md)
say the Lean proof "differs from the arguments in the accompanying papers": it uses the monopole count but not the
Yamabe computation or the Khovanov argument, so the 175-page Khovanov proof is not formalized. I searched the Lean files
for `sorry` and new axioms and found none, but I did not build or run the checker, and I haven't seen anyone outside
OpenAI report that they have. And the repository itself says that some unformalized results "could have issues".

## Why it's worth knowing

If it holds, two long-running programs from different corners of the subject, link homology and gauge theory, each
produce exotic four-spheres. The natural next questions: what do the new spheres look like as handle diagrams, and does
the smooth Schoenflies problem (is every smooth 3-sphere in $S^4$ standard?) fall the same way? The Khovanov paper says
explicitly that it leaves Schoenflies open.

## Read more

- [Release history, December 4 entry](https://github.com/openai/math/blob/main/history.md): the six manuscripts.
- [Family 381 in the manuscript map](https://github.com/openai/math/blob/main/CONTENTS.md#family-381): one-paragraph summaries.
- [Exotic four-spheres detected by Khovanov homology](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) (OpenAI preprint).
- [The exact Yamabe invariant of an exotic four-sphere](https://github.com/openai/math/blob/main/preprints/The-exact-Yamabe-invariant-of-an-exotic-four-sphere-December-4-2026/paper.pdf) (OpenAI preprint).
