---
title: "Any 2n − 1 integers: the Erdős–Ginzburg–Ziv theorem"
date: 2026-12-26
summary: "Among any 2n − 1 integers, some n of them have a sum divisible by n. A proof for primes from the Chevalley–Warning theorem, the step from primes to all n, why 2n − 1 can't be lowered, and the planar version, Kemnitz's conjecture, settled by two students in 2003."
tags: [combinatorics, number theory, additive combinatorics, classic results]
---

**TL;DR.** I found no new story from December 24–26 that I could confirm from a source I could read. OpenAI's repository of model-generated mathematics still stops at its December 19 update, [covered here](/digest/2026-12-20-birch-swinnerton-dyer). So today's entry is a classic with a short proof. **Among any $2n-1$ integers, some $n$ of them have a sum divisible by $n$.** Erdős, Ginzburg and Ziv proved this in 1961. It became a founding result of zero-sum combinatorics. The proof below uses polynomials over a finite field, and the planar version stayed open for twenty years.

## The statement

**Theorem** (Erdős–Ginzburg–Ziv, 1961). Let $n \ge 1$ and let $a_1, \dots, a_{2n-1}$ be integers, repeats allowed. Then there is a set $I \subseteq \{1, \dots, 2n-1\}$ with $|I| = n$ and
$$
\sum_{i \in I} a_i \equiv 0 \pmod n.
$$

**$2n-1$ is the right number.** Take $n-1$ copies of $0$ and $n-1$ copies of $1$. Any $n$ of these $2n-2$ numbers include $k$ ones with $1 \le k \le n-1$, so the sum is $k$, which is not divisible by $n$.

Compare this with the easier pigeonhole fact: among any $n$ integers, *some nonempty* subset has sum divisible by $n$ (look at the $n$ prefix sums). The theorem is harder because it fixes the size of the subset.

## Step 1: primes, via Chevalley–Warning

**Chevalley–Warning theorem.** Let $f_1, \dots, f_r$ be polynomials over $\mathbb{F}_p$ in $N$ variables with $\sum_j \deg f_j < N$. Then the number of common zeros in $\mathbb{F}_p^N$ is divisible by $p$.

Let $n = p$ be prime and set $N = 2p-1$. Consider
$$
f_1 = \sum_{i=1}^{2p-1} x_i^{\,p-1}, \qquad f_2 = \sum_{i=1}^{2p-1} a_i\, x_i^{\,p-1}.
$$
Their degrees add up to $2(p-1) = 2p-2 < 2p-1$. The zero vector is a common zero, so the number of common zeros is a positive multiple of $p$, and there is a nonzero one, $x$. Let $I = \{ i : x_i \ne 0 \}$. By Fermat's little theorem $x_i^{p-1} = 1$ for $i \in I$ and $0$ otherwise. So:

- $f_1(x) = 0$ says $|I| \equiv 0 \pmod p$. Since $1 \le |I| \le 2p-1$, we get $|I| = p$.
- $f_2(x) = 0$ says $\sum_{i \in I} a_i \equiv 0 \pmod p$.

That is the theorem for primes. $\blacksquare$

## Step 2: from $m$ and $n$ to $mn$

Suppose the theorem holds for $m$ and for $n$. Take $2mn - 1$ integers.

1. As long as at least $2m-1$ of them are unused, the case $m$ gives $m$ unused ones whose sum is divisible by $m$. Set them aside as a block.
2. After $2n-2$ blocks, $(2n-2)m$ numbers are used and $2mn - 1 - (2n-2)m = 2m-1$ remain, so we get a $(2n-1)$-th block.
3. Write the block sums as $m s_1, \dots, m s_{2n-1}$. The case $n$ gives $n$ of the $s_j$ with sum divisible by $n$.
4. The union of those $n$ blocks has $mn$ numbers, and its sum is $m \cdot (\text{a multiple of } n)$, which is divisible by $mn$. $\blacksquare$

Since every $n$ is a product of primes, Steps 1 and 2 prove the theorem. Step 2 is a useful pattern for Putnam-style problems: if a statement multiplies well, you only need the primes.

## The planar version: Kemnitz's conjecture

Replace integers by lattice points in the plane. How many points in $\mathbb{Z}^2$ guarantee $n$ of them whose coordinate sums are both divisible by $n$, that is, whose centroid is a lattice point?

**$4n-3$ is needed.** Take $n-1$ copies of each corner of the unit square, $(0,0)$, $(1,0)$, $(0,1)$, $(1,1)$. These are $4n-4$ points, and no $n$ of them work.

Kemnitz conjectured in 1983 that $4n-3$ points always suffice. Partial results came first: Alon and Dubiner proved $6n-5$ points suffice (1993), and Rónyai proved $4p-2$ for primes $p$ (2000). The full conjecture was proved independently in autumn 2003 by **Christian Reiher**, then an undergraduate, and **Carlos di Fiore**, then a high school student. Reiher's paper appeared in the *Ramanujan Journal* in 2007 ([arXiv:1603.06161](https://arxiv.org/abs/1603.06161)). Step 2 works the same way here, so again only primes matter. For primes, Reiher combines Chevalley–Warning with careful counting of the zero sets of several polynomials.

In three dimensions and higher, the cube corners give the lower bound $(n-1)2^d + 1$ in dimension $d$, but the exact numbers are not known in general. This is one of the main open problems in the area.

## What I checked

By computer: every multiset of $2n-1$ residues mod $n$ has a zero-sum $n$-subset, for $n = 1, \dots, 7$. The $0/1$ example with $2n-2$ numbers fails for each of these $n$. Every multiset of $4n-3$ lattice points mod $n$ has $n$ points with zero sum, for $n = 2, 3$. The $4n-4$ corner example fails for both. The two proofs above are written out in full.

## Why it's worth knowing

- **Polynomials count things.** Chevalley–Warning turns a combinatorial question into the number of zeros of a low-degree polynomial. The same idea runs through Alon's Combinatorial Nullstellensatz and the polynomial method.
- **Zero-sum theory.** The theorem started a field that asks, for a finite abelian group $G$, how long a sequence must be before it has a zero-sum subsequence of a given kind (the Davenport constant, the EGZ constant). Many exact values are still unknown.
- **Contest mathematics.** EGZ and its proof patterns, prefix sums, reduction to primes and Chevalley–Warning, show up in olympiad and Putnam problems.

**Sources.** Reiher, "On Kemnitz' conjecture concerning lattice points in the plane", [arXiv:1603.06161](https://arxiv.org/abs/1603.06161) (*Ramanujan Journal* 13, 2007). The 1961 date, the Alon–Dubiner and Rónyai bounds and the 2003 independent proofs are taken from search summaries of Reiher's paper and of reference articles. The two proofs and the extremal examples were checked by me directly.
