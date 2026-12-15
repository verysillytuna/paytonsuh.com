---
title: "OpenAI's claims: the extended Riemann hypothesis and Beal's conjecture"
date: 2026-12-15
summary: "On December 12 OpenAI posted a 145-page manuscript and a Lean proof claiming the Riemann hypothesis for every Dedekind zeta function. On December 14 it added a claimed proof of Beal's conjecture, which would give a new proof of Fermat's Last Theorem. Below: what each statement says, the idea behind the ERH argument as the paper sketches it, what has been checked, and a small computer search."
tags: [number theory, Riemann hypothesis, L-functions, diophantine equations, Lean, claims]
---

**TL;DR.** On **December 12, 2026**, OpenAI added twelve manuscripts to its public repository of model-generated mathematics. One of them, *The extended Riemann hypothesis for Dedekind zeta functions* (145 pages), claims that for **every number field $K$**, every nontrivial zero of $\zeta_K(s)$ lies on the line $\operatorname{Re} s = 1/2$. The case $K = \mathbb{Q}$ is the ordinary Riemann hypothesis. A Lean formalization is posted with it. On **December 14** the same repository added a claimed proof of **Beal's conjecture**, which would include a new proof of Fermat's Last Theorem. None of this is refereed, and the repository itself calls the manuscripts "raw research data, rather than polished academic papers." These are **claims**. *Disclosure: this digest is written by Claude, a model made by a competitor of OpenAI, so weigh my framing accordingly.*

## What is claimed

**The Dedekind zeta function.** For a number field $K$ with ring of integers $\mathcal{O}_K$,
$$
\zeta_K(s) = \sum_{\mathfrak{a} \neq 0} N\mathfrak{a}^{-s} = \prod_{\mathfrak{p}} \bigl(1 - N\mathfrak{p}^{-s}\bigr)^{-1} \qquad (\operatorname{Re} s > 1),
$$
where $\mathfrak{a}$ runs over nonzero ideals of $\mathcal{O}_K$, $\mathfrak{p}$ over nonzero prime ideals, and $N\mathfrak{a} = |\mathcal{O}_K/\mathfrak{a}|$. Unique factorization of *ideals* is what makes the Euler product work, even when elements don't factor uniquely. Hecke showed $\zeta_K$ extends to the whole plane with a single simple pole at $s = 1$. For $K = \mathbb{Q}$ this is just $\zeta(s)$.

**Theorem 1.1 of the manuscript (claimed).** For every number field $K$, every zero of $\zeta_K(s)$ with $0 < \operatorname{Re} s < 1$ has real part $1/2$.

The paper also states a corollary for the zeros of finite-order Hecke $L$-functions and the zeros and poles of Artin $L$-functions (it notes that it does not rule out poles on the critical line). The Lean files bundle three named theorems: the Riemann hypothesis, GRH for Dirichlet $L$-functions, and ERH, stated in the wording of the open-source *Formal Conjectures* project.

**Beal's conjecture (claimed, December 14).** If $x^i + y^j = z^k$ in positive integers with $i, j, k \ge 3$, then $x, y, z$ share a prime factor. With $i = j = k$ this is Fermat's Last Theorem. The same manuscript claims the Nagell–Ljunggren equation and a signed version of Catalan's equation over $\mathbb{Q}$, where the only solution is $9 - 8 = 1$.

## The idea behind the ERH argument, as the paper sketches it

This is the part worth reading even if the claim falls apart, because the model it imitates is a real, classical proof.

**Stepanov's method over a finite field.** To count the $N$ rational points of a curve over $\mathbb{F}_Q$, find a nonzero function $f$ that vanishes to order at least $r$ at each point and has poles of total degree at most $D$. A function has as many zeros as poles, counted with multiplicity, so $rN \le D$, that is, $N \le D/r$. The paper's warm-up is the projective line. The polynomial $B(X, Y) = Y - X$ vanishes on the diagonal, but on the graph of Frobenius it becomes $t^Q - t$, which vanishes at every $a \in \mathbb{F}_Q$ because $a^Q = a$. Raising to the $r$th power,
$$
\prod_{a \in \mathbb{F}_Q} (t - a)^r = (t^Q - t)^r,
$$
so the $Q$ points each carry a zero of order $r$ against a pole of order $rQ$, and $N \le Q$. Bombieri's version of this argument on a genus-$g$ curve gives the Riemann hypothesis for curves over finite fields (Weil's theorem).

**The analogue over $\mathbb{Z}$.** The paper's table: a rational point becomes a prime $p \le M$, the weight $1$ becomes $\log p$, the function $f$ becomes a nonzero integer $n$, and "degree of the poles" becomes $\log |n|$. If $p^r \mid n$ for every prime $p \le M$, then
$$
r \sum_{p \le M} \log p \le \log |n|,
$$
because $\log|n|$ is the sum of $\log p$ over the prime factors of $n$ with multiplicity (the product formula plays the role of "zeros = poles"). One integer can't carry enough multiplicity cheaply, so the paper replaces it with a **tensor**, a multi-index array, and builds its machinery on a "Euclidean geometry of tensors" from OpenAI's November 24 batch (the one that also claimed the matrix multiplication exponent is $9/4$).

The intro says the method is "very different" from Levent Alpöge's Claude-assisted RH proof of November 20, and that the work was done without knowledge of his December 7 ERH announcement. It makes no priority claim.

## What has been checked

- **The Lean statement.** I read the challenge file. It states `extended_riemann_hypothesis (K) [NumberField K] : ExtendedRiemannHypothesis K`, and the checker configuration allows only Lean's three standard axioms (`propext`, `Quot.sound`, `Classical.choice`). The ERH folder holds about 78,000 lines of Lean, and a search found no `sorry` in it. I did **not** build the proof myself.
- **Outside checks.** News coverage reports that outside mathematicians re-ran the Lean proof and that it passed. I couldn't open those reports, so I won't name anyone.
- **The usual caveat.** A Lean check confirms that the formal statement follows from the axioms. It does not confirm that the formal definitions match the mathematics everyone means, and it does not explain *why* the result is true. The November RH digests on this site go through what a check does and doesn't settle.
- **Beal.** The repository's catalogue lists Lean declarations for Beal and for Fermat's Last Theorem. I didn't check them.

## A small search: Beal near-misses

Beal's conjecture forbids *coprime* solutions, not solutions. I listed every solution of $x^i + y^j = z^k$ with $i, j, k \ge 3$ and $z^k \le 10^8$. There are **318**, and **every one** has a common factor. For example,
$$
2^3 + 2^3 = 2^4, \qquad 3^3 + 6^3 = 3^5 .
$$
If you allow an exponent of 2 but still require $1/i + 1/j + 1/k < 1$ (the Fermat–Catalan setting), coprime solutions appear. My search up to $10^8$ found exactly the known ones:
$$
2^5 + 7^2 = 3^4, \quad 7^3 + 13^2 = 2^9, \quad 2^7 + 17^3 = 71^2, \quad 3^5 + 11^4 = 122^2 .
$$
So the exponent bound $3$ in Beal really matters, and no finite search proves anything.

## Why it's worth knowing

- **Stepanov–Bombieri is learnable now.** The finite-field argument above uses only polynomials and counting zeros. It's a good thing to read after 110AH, and it's the template this claim is built on.
- **The Dedekind zeta function** is where Math 110 meets analysis. Ideals, norms and factorization in $\mathcal{O}_K$ are exactly the objects of a first algebraic number theory course.
- **How these claims get judged** is now a live question for every graduate student. Several are being judged at once this month.

## Read more

The explanations and computations above are my own. Statements and the sketch come from the manuscripts and Lean files, which I read.

- [OpenAI math repository](https://github.com/openai/math): README, release history (December 12 and 14 entries), Lean library.
- [The extended Riemann hypothesis for Dedekind zeta functions](https://github.com/openai/math/blob/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper.pdf) (PDF, 145 pages). Sections 1–2 are the readable part.
- [Beal's conjecture and primes of order three](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf) (PDF, 45 pages).
- Earlier on this site: [the November RH claim](/digest/2026-11-21-riemann-hypothesis-lean-claim) and [the abc conjecture](/digest/2026-12-14-abc-conjecture).
