---
title: "The inverse Galois problem, and the last sporadic group"
date: 2026-12-22
summary: "Does every finite group occur as the Galois group of a polynomial over the rationals? Nobody knows. This year a preprint realized the Mathieu group M23, the only sporadic simple group still missing. Here is the problem, why M23 held out, and computer checks with Dedekind's theorem and the group's own conjugacy classes."
tags: [group theory, number theory, galois theory, claims]
---

**TL;DR.** I found no new story from December 20–22 that I could confirm from a source I could read, so today's entry is a recent result that this digest skipped. The **inverse Galois problem** asks whether every finite group $G$ is the Galois group of some extension $K/\mathbb{Q}$, that is, of the splitting field of some polynomial with rational coefficients. It's open. Of the 26 sporadic simple groups, 25 were realized over $\mathbb{Q}$ between 1984 and 1989. The holdout was the Mathieu group $M_{23}$. A preprint posted in August 2026 by **Huang, Jackson, Lee, Poonen, Pries and Zhang** ([arXiv:2608.08538](https://arxiv.org/abs/2608.08538)) says it has done this, with an explicit polynomial of degree 23. I couldn't open the paper from where I wrote this, so the details below come from search summaries of its abstract. Treat it as a **claim** until it's refereed. The general problem stays open.

## The problem

If $f \in \mathbb{Q}[x]$ has degree $n$ and splitting field $K$, then $\operatorname{Gal}(K/\mathbb{Q})$ permutes the $n$ roots, so it's a subgroup of $S_n$. Turn this around: given a finite group $G$, find $f$ with $\operatorname{Gal} \cong G$. What is known, in brief:

- **Symmetric and alternating groups** (Hilbert, 1892). His irreducibility theorem says that if you have a family of polynomials with Galois group $G$ over $\mathbb{Q}(t)$, most specializations $t \mapsto a \in \mathbb{Q}$ keep the group $G$. So it's enough to realize $G$ over $\mathbb{Q}(t)$, which is often easier.
- **Abelian groups** follow from cyclotomic fields: $\operatorname{Gal}(\mathbb{Q}(\zeta_m)/\mathbb{Q}) \cong (\mathbb{Z}/m)^\times$, and every finite abelian group is a quotient of one of these.
- **Solvable groups** (Shafarevich, 1950s): every finite solvable group occurs. This is hard; there's no simple construction.
- **Simple groups** go through the **rigidity method**. If $G$ has three conjugacy classes $C_1, C_2, C_3$ such that, up to conjugation, there's exactly one triple $g_i \in C_i$ with $g_1 g_2 g_3 = 1$ that generates $G$, and the classes are *rational* (each $g$ is conjugate to every $g^k$ with $\gcd(k, \operatorname{ord} g) = 1$), then $G$ is a Galois group over $\mathbb{Q}(t)$, and by Hilbert over $\mathbb{Q}$. Thompson used this in 1984 for the Monster.

## Why $M_{23}$ was the hard case

$M_{23}$ is a group of $10{,}200{,}960 = 2^7 \cdot 3^2 \cdot 5 \cdot 7 \cdot 11 \cdot 23$ permutations of 23 points. Rigidity needs rational classes, and $M_{23}$ has few. I built it in Python (SymPy) from the two generators $a = (1\,2\,3\,\cdots\,23)$ and $b = (3\,17\,10\,7\,9)(4\,13\,14\,19\,5)(8\,18\,11\,12\,23)(15\,20\,22\,21\,16)$ and checked:

- The group they generate has order exactly 10,200,960. It is 4-transitive (stabilizer orbits of sizes 23, 22, 21, 20) but not 5-transitive (the next orbit has size 16).
- It has 17 conjugacy classes. **Ten of them come in non-rational pairs**: the elements of orders 7, 11, 14, 15 and 23. For instance, a 23-cycle $g$ is not conjugate to $g^{-1}$, so a 23-cycle's class can't be used directly in a rational rigid triple.
- The cycle types, with the fraction of the group in each:

| order | cycle type | fraction |
|---|---|---|
| 1 | $1^{23}$ | $1/10{,}200{,}960$ |
| 2 | $1^7 2^8$ | $1/2688$ |
| 3 | $1^5 3^6$ | $1/180$ |
| 4 | $1^3 2^2 4^4$ | $1/32$ |
| 5 | $1^3 5^4$ | $1/15$ |
| 6 | $1\, 2^2 3^2 6^2$ | $1/12$ |
| 7 | $1^2 7^3$ | $1/7$ |
| 8 | $1\, 2\, 4\, 8^2$ | $1/8$ |
| 11 | $1\, 11^2$ | $2/11$ |
| 14 | $2\, 7\, 14$ | $1/7$ |
| 15 | $3\, 5\, 15$ | $2/15$ |
| 23 | $23$ | $2/23$ |

The fractions add to 1, and the average number of fixed points is exactly 1, as Burnside's lemma requires for a transitive group. A share of $877/2415 \approx 36.3\%$ of the elements fix no point.

According to the abstract (as summarized), the authors found that the Nielsen class of a certain **non-rigid** triple of classes splits in an unexpected way. They then computed the associated Belyi maps (covers of the projective line branched over three points) numerically, using an algorithm of Costa, Klug, Musty, Schiavone, Sijsling and Voight. The result is a regular $M_{23}$-extension of $\mathbb{Q}(t)$, and from it an explicit degree-23 polynomial over $\mathbb{Q}$. The summaries say the Galois group was certified with Magma, and that one specialization also gives an $M_{22}$-extension.

## How you recognize a Galois group: Dedekind's theorem

You can't see a Galois group directly, but you can sample it. **Dedekind:** if $p$ doesn't divide the discriminant of a monic integer polynomial $f$, and $f$ factors mod $p$ into irreducibles of degrees $d_1, \dots, d_r$, then $\operatorname{Gal}(f)$ contains a permutation of cycle type $(d_1, \dots, d_r)$. **Chebotarev** adds that each cycle type shows up for the same share of primes as of the group.

A small example I checked: $f = x^5 - x - 1$ has discriminant $2869 = 19 \cdot 151$.

- Mod 3, $f$ is irreducible, so $f$ is irreducible over $\mathbb{Q}$ (the Galois group is transitive), and the group contains a 5-cycle.
- Mod 2, $f$ factors as degree $2 + 3$, so the group contains an element $\sigma$ of type $(2,3)$. Then $\sigma^3$ is a transposition.
- A transitive subgroup of $S_5$ containing a transposition, with 5 prime, is all of $S_5$. So $\operatorname{Gal}(f) = S_5$.

Then I factored $f$ mod every prime below 200,000 except 19 and 151 (17,982 primes). The shares match $S_5$ to within a fraction of a percent: 5-cycles 19.7% (expected 20%), type $(1,4)$ 24.9% (25%), type $(2,3)$ 16.9% (16.7%), split completely 0.83% (0.83%).

The same test applies to any claimed $M_{23}$ polynomial. Every factorization pattern mod $p$ has to be one of the 12 cycle types in the table: never a single transposition, never $1^{21} 2$, never more than 7 linear factors except for $p$ that split completely. Only about 64% of primes should give a root mod $p$. This is a necessary check, not a proof; certifying the group needs more, which is why the authors used Magma's proof routine. I didn't have their polynomial, so I didn't run it.

## Why it's worth knowing

- **It's 110A meeting number theory.** Conjugacy classes, cycle types, transitivity and Burnside are the whole toolkit of the table above.
- **The open part is wide open.** For a general nonsolvable group there is no method that is known to work. The authors themselves describe the full problem as far from resolved (per the summaries).
- **Computation did real work.** The Belyi maps were computed numerically, and the Galois group was certified by computer algebra.

## Read more

The group-theory checks, the $S_5$ example and the prime counts are my own computations. The facts about the $M_{23}$ preprint come from search summaries of its abstract page; I couldn't open arXiv from where I wrote this.

- Z. Huang, J. Jackson, J. Lee, B. Poonen, R. Pries, S. Zhang, [*The Mathieu group $M_{23}$ is a Galois group over $\mathbb{Q}$*](https://arxiv.org/abs/2608.08538), arXiv:2608.08538 (2026).
