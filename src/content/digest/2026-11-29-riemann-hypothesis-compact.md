---
title: "The Riemann hypothesis proof, rewritten in 76,000 lines"
date: 2026-11-29
summary: "On November 25 a shorter Lean rewriting of Levent Alpöge's Riemann hypothesis proof appeared: a 300,000-line readable edition and a 76,000-line compact one, against about 17 million lines in the original. I counted the compact edition and read its guide. It is short enough to read, which is new, but nobody has read it yet."
tags: [number theory, Riemann hypothesis, L-functions, Lean, formalization]
---

**TL;DR.** Fourth entry on the Lean proof of the **Riemann hypothesis** (after Nov 21, 22 and 23). On November 25, 2026, the repository [lsernau/grh-lean](https://github.com/lsernau/grh-lean) posted a shorter rewriting of Levent Alpöge's proof in two editions: a *readable* one of about 300,000 lines and a *compact* one of about **76,000 lines**. The original ran to about 17 million lines in roughly 175,000 files. Both editions prove the same five theorems (RH, and GRH for Dirichlet L-functions) from Lean's three standard axioms, according to their READMEs. The status is the same as before: the machine checks pass, and **no mathematician has yet read the proof through**. The difference is that this one could be read.

## What was released

The repository says it is a "research artifact", not maintained, and that the Lean text and documents were written by Claude, following Alpöge's method. Many steps use different arguments from the original, and some background was carried over from it and rewritten. The license is Apache 2.0.

I cloned it and counted the compact edition (`grh-compact/`) myself:

| | Files | Lines in all | Code lines (no comments or blanks) |
|---|---|---|---|
| `src/Lib`: background results missing from Mathlib | 573 | 77,850 | |
| `src/New`: the argument itself | 219 | 34,948 | |
| Whole compact edition | 796 | 112,854 | **76,149** |
| Readable edition (`grh/`) | 805 | 477,151 | |

*Table 1: line counts of the `main` branch at its Nov 25 commit, counted on Nov 29.*

So the "76,000" figure checks out, and about a third of the compact edition is the argument proper. The rest is background (class field theory, Galois representations of eigenforms, p-adic Hodge theory, and more) proved in weaker forms that suffice here, as the guide says.

## What its README says was checked

The README for the compact edition says it was checked in three ways. Every file compiles with the pinned Lean (v4.35.0) and Mathlib, with no `sorry`, and is replayed through Lean's kernel. `#print axioms` gives only `propext`, `Classical.choice` and `Quot.sound`. And the authors ran [Comparator](https://github.com/leanprover/comparator), which checks the proofs against a separate `Challenge.lean` holding the five statements with `sorry` in place of proofs. These are the repository's own reports. I haven't run the build (it needs one to two hours on 12 cores and 24 GB of memory, and Comparator needs 64 GB), and I couldn't find an independent report I was able to read.

As with the original, to trust the result you only need to read `src/Statements.lean`, which imports only Mathlib, and the five theorem statements. One caveat from Nov 23 still applies: the GRH statements say nothing about zeros with real part at most 0.

## What the argument looks like

The proof was a black box at 17 million lines. The compact edition's guide and the header of `src/New/Main.lean` now describe its shape. In outline, as those files put it:

- **The target.** For every Dirichlet character $\chi$, $L(s,\chi) \neq 0$ when $\operatorname{Re} s > \tfrac12$ (except the pole at $s = 1$). The functional equation then puts every nontrivial zero on the line $\operatorname{Re} s = \tfrac12$.
- **The reduction.** That non-vanishing follows from a *one-sided* bound: the error in a weighted count of primes in a residue class is eventually at most $x^{8\varepsilon - 1/2}$ (the lemma `eventually_primeError_le_rpow`).
- **The squeeze.** The bound comes from one quantity, the covolume of a lattice of theta lifts between unitary groups, bounded from above and below. The upper bound uses Theorems A and B ("short forms", "enough forms"). The lower bound, Theorem C ("integral forms are long"), uses congruences, Galois representations and Selmer groups. The product formula for heights glues the two together, and the gap between them is the prime-counting error.

Among its "related work" the header lists Bombieri's 1973 Bourbaki talk on counting points on curves over finite fields, which is the classical proof of the Riemann hypothesis *for curves over finite fields* (Stepanov's method). That is the files' own pointer, not a claim I can assess.

**Why a bound on primes gives no zeros** (the classical version, which you can check). Let $\psi(x,\chi) = \sum_{n \le x} \chi(n)\Lambda(n)$. For $\operatorname{Re} s > 1$, partial summation gives

$$-\frac{L'(s,\chi)}{L(s,\chi)} = \sum_{n\ge1} \frac{\chi(n)\Lambda(n)}{n^s} = s\int_1^\infty \psi(x,\chi)\, x^{-s-1}\,dx.$$

If $\chi$ is non-principal and $\psi(x,\chi) = O(x^{1/2+\varepsilon})$ for every $\varepsilon > 0$, the integral converges and is analytic for $\operatorname{Re} s > \tfrac12$. So $L'/L$ has no poles there, and $L(s,\chi)$ has no zeros. For principal $\chi$, subtract the main term $x$ first. That is the classical, two-sided form of the reduction. The Lean proof gets by with a one-sided bound, and I haven't checked how.

## What to watch

- **A human reading.** The readable edition ships with `GUIDE.md`, an index of the three main theorems, and `REFERENCES.md`, which says which citations were compared with their sources. The next real step is a mathematician reading the 35,000 lines of `src/New` and writing the argument as a paper.
- **Independent checks** of the new editions, like the ones on Nov 21–23 for the original.

## Read more

I read the repository (README, compact README, guide, `src/Main.lean`, the header of `src/New/Main.lean`) and counted its files myself. The rest comes from this digest's earlier entries.

- [lsernau/grh-lean](https://github.com/lsernau/grh-lean): both editions, with `GUIDE.md` and `REFERENCES.md`.
- [leanprover/comparator](https://github.com/leanprover/comparator): the tool that checks a proof against separately written statements.
- Earlier entries: [Nov 21](/digest/2026-11-21-riemann-hypothesis-lean-claim/), [Nov 22](/digest/2026-11-22-riemann-hypothesis-certified/), [Nov 23](/digest/2026-11-23-riemann-hypothesis-second-statement/).
