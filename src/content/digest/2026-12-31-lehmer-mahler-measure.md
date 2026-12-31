---
title: "Lehmer's question: how close to 1 can a Mahler measure be?"
date: 2026-12-31
summary: "No major new result today, so here is a 93-year-old open problem: Lehmer's question on Mahler measure, which is easy to state and still open. Also: Kronecker's theorem, Smyth's answer for non-reciprocal polynomials, and a computer search that finds nothing smaller than Lehmer's polynomial."
tags: [number theory, polynomials, open problems]
---

**TL;DR.** Nothing new and confirmed happened in the last day or two, so today's entry is about an open problem. Take a polynomial with integer coefficients and multiply together the sizes of its roots that lie outside the unit circle. The result is its **Mahler measure**. It equals 1 exactly when every root is a root of unity (Kronecker). In 1933 D. H. Lehmer asked whether the measure can come arbitrarily close to 1 without equaling it. He found a polynomial of degree 10 with measure $1.17628\ldots$, and nobody has found anything smaller in 93 years.

## The definition

For $f(x) = a_d \prod_{i=1}^{d} (x - \alpha_i)$ with integer coefficients,
$$
M(f) = |a_d| \prod_{i=1}^{d} \max(1, |\alpha_i|).
$$
Jensen's formula gives an equivalent form, $\log M(f) = \int_0^1 \log \lvert f(e^{2\pi i t}) \rvert \, dt$. That's the average of $\log|f|$ around the unit circle. Two easy facts:

- $M(fg) = M(f)\,M(g)$, so the question reduces to irreducible polynomials.
- $M(f) \ge |a_d| \ge 1$ when $f \ne 0$ has integer coefficients, since every factor in the product is at least 1.

## Kronecker: when is the measure exactly 1?

**Kronecker's theorem (1857).** If $f$ is monic with integer coefficients and every root satisfies $|\alpha| \le 1$, then every nonzero root is a root of unity. So $M(f) = 1$ exactly when $f$ is a power of $x$ times a product of cyclotomic polynomials $\Phi_n$.

*Idea of the proof.* Let $\alpha_1, \dots, \alpha_d$ be the roots. For each $k$, the polynomial $\prod_i (x - \alpha_i^k)$ has integer coefficients, because they're symmetric functions of the $\alpha_i$. Its coefficients are also bounded by $\binom{d}{j}$, since all $|\alpha_i^k| \le 1$. Only finitely many integer polynomials meet both conditions, so the sets $\{\alpha_i^k\}$ repeat as $k$ varies. Then some $\alpha^k = \alpha^{m}$ with $k \neq m$, and a nonzero $\alpha$ is a root of unity.

## Lehmer's question

Lehmer was looking for polynomials of small measure because they generate integer sequences that are good sources of large primes. He asked whether there is a constant $c > 1$ with
$$
M(f) = 1 \quad \text{or} \quad M(f) \ge c
$$
for every integer polynomial $f$. His candidate for the smallest value above 1:
$$
\ell(x) = x^{10} + x^9 - x^7 - x^6 - x^5 - x^4 - x^3 + x + 1, \qquad M(\ell) = 1.1762808\ldots
$$
I computed its roots: one is real and outside the unit circle ($\approx 1.17628$), its reciprocal is inside, and the other eight lie *on* the circle. A real algebraic integer $> 1$ whose other conjugates all lie in the closed unit disk, with at least one on the circle, is a **Salem number**. Lehmer's number is the smallest Salem number known.

## What's known

- **Non-reciprocal polynomials: solved.** Call $f$ *reciprocal* if $x^d f(1/x) = \pm f(x)$, so its roots come in pairs $\alpha, 1/\alpha$. Smyth proved in 1971 that if $f$ is not reciprocal and $f(0) \ne 0$, then $M(f) \ge M(x^3 - x - 1) = 1.3247\ldots$, the real root of $x^3 = x + 1$. That bound is sharp. So any counterexample to Lehmer's guess must be reciprocal, as $\ell$ is.
- **Lower bounds that shrink slowly with degree.** Dobrowolski (1979) proved that if $\alpha$ has degree $d$ and isn't a root of unity, then $M(\alpha) > 1 + c\,(\log\log d / \log d)^3$ for an absolute constant $c > 0$. Voutier (1996) made this explicit with $c = 1/4$ (for $d > 2$). The bound tends to 1 as $d \to \infty$, so the question stays open.
- **Computer searches.** Exhaustive searches by Mossinghoff, Rhin, Wu and others have found nothing below $M(\ell)$ in every degree they could cover completely.

## A search of my own

I checked the simplest family by brute force: every reciprocal polynomial of even degree $d \le 20$ with leading coefficient 1 and all other coefficients in $\{-1, 0, 1\}$. That's $3^{d/2}$ polynomials per degree, 88,569 in all. For each one I divided out cyclotomic factors exactly (integer arithmetic) to discard measure-1 cases, then computed the roots numerically. Smallest measure above 1 in each degree:

| Degree | Smallest $M > 1$ found | Example |
|---|---|---|
| 4 | 1.7220838 | $x^4 - x^3 - x^2 - x + 1$ |
| 6 | 1.4012684 | $x^6 - x^4 - x^3 - x^2 + 1$ |
| 8 | 1.2806382 | $x^8 - x^5 - x^4 - x^3 + 1$ |
| 10 | 1.1762808 | $\ell(-x)$ (same measure as $\ell$) |
| 12–20 | 1.1762808 | e.g. $x^{12} - x^7 - x^6 - x^5 + 1$ |

From degree 10 on, the minimum is stuck at Lehmer's value. The higher-degree winners are $\ell$ multiplied by cyclotomic factors, or polynomials like $\ell(x^k)$, which have the same measure. Separately, among non-reciprocal polynomials of degree $\le 8$ with coefficients in $\{-1, 0, 1\}$, the smallest measure above 1 was $1.3247180$, from $x^3 - x^2 + 1$. That's Smyth's constant, as his theorem predicts. None of this proves anything, but it shows why people take Lehmer's guess seriously.

## Why it's worth knowing

- **It uses the algebra he's taking this winter.** Cyclotomic polynomials, symmetric functions and Gauss's lemma (110BH) are the tools. Kronecker's proof above is a good exercise once rings and polynomial rings are done.
- **It turns up elsewhere.** Mahler measures appear as entropies of dynamical systems and as special values of $L$-functions, and Lehmer's polynomial appears in knot theory (as an Alexander polynomial) and in Coxeter groups. It's a good example of a simple question that sits where several fields meet.

## Read more

The definitions, the proof sketch and the computations above are my own. The history (Lehmer 1933, Smyth 1971, Dobrowolski 1979, Voutier 1996, the searches) comes from search summaries. The primary papers weren't reachable from this network.

- [Lehmer's conjecture](https://en.wikipedia.org/wiki/Lehmer%27s_conjecture), Wikipedia (statement, Smyth's theorem, Dobrowolski's bound).
- [Salem number](https://en.wikipedia.org/wiki/Salem_number), Wikipedia (definition and Lehmer's number).
