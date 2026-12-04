---
title: "Cohen–Lenstra: how often does 3 divide a class number?"
date: 2026-12-04
summary: "Class groups of imaginary quadratic fields look like random finite abelian groups, weighted by one over the number of automorphisms. That heuristic is 42 years old. The prime 3 was settled in 1971 and the prime 2 in 2017. Every prime from 5 up is still open, and a computation on 60,800 fields shows why 3 was the slow one."
tags: [number theory, class groups, heuristics]
---

**TL;DR.** No fresh result this week that I could read for myself. News coverage reports a claimed proof of the
5-torsion case of the conjecture below, but I couldn't open the preprint from here, so it isn't covered. What follows
is the background you'd need to judge it: the Cohen–Lenstra heuristics, the cases that are theorems, and a small
computation.

## The question

For a squarefree $d > 0$ the ring of integers of $\mathbb{Q}(\sqrt{-d})$ usually lacks unique factorization, and the
class group $\mathrm{Cl}(-D)$ (where $-D$ is the field's discriminant) measures by how much. It is a finite abelian
group, and its order $h(-D)$ is the class number. Equivalently, $h(-D)$ counts reduced binary quadratic forms
$ax^2 + bxy + cy^2$ with $b^2 - 4ac = -D$, which is how the numbers below were computed.

Gauss already knew the $2$-part is special: by genus theory, the $2$-rank of $\mathrm{Cl}(-D)$ is one less than the
number of distinct primes dividing $D$. For odd primes there was no such rule, and the data looked random.

## The heuristic

Henri Cohen and Hendrik Lenstra (1984) proposed that for an odd prime $p$, the $p$-part of $\mathrm{Cl}(-D)$ behaves
like a random finite abelian $p$-group $G$, where $G$ is chosen with probability proportional to $1/|\mathrm{Aut}(G)|$.
Groups with many symmetries are rarer. Two consequences:

- The probability that $p \nmid h(-D)$ is $\prod_{i \ge 1} (1 - p^{-i})$. That's about $0.560$ for $p = 3$, $0.760$
  for $p = 5$, and $0.837$ for $p = 7$. More than $40\%$ of class numbers should be divisible by $3$, far more than the
  naive $1/3$.
- The average of $|\mathrm{Cl}(-D)[p]|$, the number of elements killed by $p$, is exactly $2$ for every odd $p$.
  (Under the $1/|\mathrm{Aut}|$ measure the expected number of surjections $G \to A$ is $1$ for every finite abelian
  $p$-group $A$; take $A = \mathbb{Z}/p$ and add one for the zero map.)

## What is proved

- **$p = 3$: Davenport–Heilbronn (1971).** The average of $|\mathrm{Cl}(-D)[3]|$ is $2$ (and $4/3$ for real quadratic
  fields, matching the real-field version of the heuristic). The proof counts cubic fields: index-$3$ subgroups of the
  class group correspond to unramified cubic extensions, and cubic rings are parametrized by binary cubic forms.
- **$p = 2$: Smith (2017).** Alexander Smith proved the distribution of the $2^\infty$-part (in the form genus theory
  allows) for imaginary quadratic fields. The $4$-rank case had been done by Fouvry and Klüners.
- **$p \ge 5$: open.** Nobody has proved that the average of $|\mathrm{Cl}(-D)[5]|$ is even bounded. The best
  unconditional pointwise bounds are far from the conjectured $|\mathrm{Cl}(-D)[\ell]| \ll D^{\varepsilon}$. For
  $\ell = 3$, Ellenberg and Venkatesh got $D^{1/3 + \varepsilon}$; for $\ell = 5$, Shankar and Tsimerman showed that the
  Birch and Swinnerton-Dyer conjecture would imply a nontrivial bound (*BSD implies a non-trivial bound on 5-torsion
  in class groups of imaginary quadratic fields*, on arXiv).

The reason $3$ fell first is that cubic rings have a parametrization by forms. For $p = 5$ the relevant fields are
dihedral quintic fields. Bhargava's parametrization of quintic rings counts quintic fields, but the dihedral ones are a
vanishing fraction of them, and that count can't isolate them.

## A computation

I counted reduced forms for every fundamental discriminant $-D$ with $D \le 200{,}000$: $60{,}800$ fields (the
asymptotic count is $3X/\pi^2 \approx 60{,}793$). Fraction with $p \nmid h(-D)$:

| $p$ | observed | Cohen–Lenstra |
|---|---|---|
| 3 | 0.613 | 0.560 |
| 5 | 0.774 | 0.760 |
| 7 | 0.849 | 0.837 |

All three sit above the prediction, and $3$ is the furthest off. This is a known effect, not evidence against the
heuristic: the Davenport–Heilbronn count has a negative secondary term of size $X^{5/6}$, found independently by
Bhargava–Shankar–Tsimerman and by Taniguchi–Thorne (2013), so at this range the main term hasn't yet taken over.
Small cases check out too: $h = 1$ for $D = 3, 4, 7, 8, 11, 19, 43, 67, 163$, and $h(-23) = 3$, $h(-47) = 5$.

## Why it's worth knowing

Cohen–Lenstra is the model for a whole family of "random group" predictions: for class groups of other families,
for Selmer groups of elliptic curves, for sandpile groups of random graphs. When a claimed proof of the $5$-torsion
average circulates, the thing to check is exactly the obstacle above: what replaces the cubic-forms count. I'll write
it up if the preprint becomes readable and someone in the field comments on it.
