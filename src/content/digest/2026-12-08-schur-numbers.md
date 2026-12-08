---
title: "Schur numbers: how long can you avoid x + y = z?"
date: 2026-12-08
summary: "Colour 1, 2, …, n with k colours so that no colour class contains a solution of x + y = z. Schur proved in 1916 that this fails once n is large enough. The largest n that works is known only for k ≤ 5: 1, 4, 13, 44, 160. The last value took a 2017 SAT computation. Below: a two-line proof of Schur's theorem and a re-run of the first four values."
tags: [combinatorics, Ramsey theory, additive combinatorics, computer-assisted proof, classic results]
---

**TL;DR.** I found no new result since yesterday that I could confirm from a source I could read, so today's entry is a classic. Colour the integers $1, 2, \dots, n$ with $k$ colours. Can you do it so that **no colour class contains $x, y, z$ with $x + y = z$** (with $x = y$ allowed)? Issai Schur proved in 1916 that for each $k$ the answer is no once $n$ is large enough. The **Schur number** $S(k)$ is the largest $n$ for which it can be done. Only five values are known: $S(1) = 1$, $S(2) = 4$, $S(3) = 13$, $S(4) = 44$, and $S(5) = 160$. The last was settled in 2017 by Marijn Heule with a SAT solver, and the proof is enormous.

## See it first

With two colours the best you can do is $\{1, 4\}$ and $\{2, 3\}$. Add $5$ and it has nowhere to go: $1 + 4 = 5$ and $2 + 3 = 5$.

With three colours, here is a colouring of $1, \dots, 13$:

| colour | numbers |
|---|---|
| A | 1, 4, 10, 13 |
| B | 2, 3, 11, 12 |
| C | 5, 6, 7, 8, 9 |

Class C works because the sum of any two of its numbers is at least $10$, which is outside it. Classes A and B are copies of the two-colour answer, shifted by $9$.

That pattern is a general construction. Given a good $k$-colouring of $1, \dots, n$, colour $n+1, \dots, 2n+1$ with a new colour (any two of them sum to more than $2n+1$), and colour $2n+1+i$ like $i$ for $i = 1, \dots, n$. A monochromatic $x + y = z$ in an old colour would have to use exactly one shifted number, and then subtracting $2n+1$ gives one in the original colouring. So $S(k+1) \ge 3S(k) + 1$, which gives $1, 4, 13, 40, 121, \dots$, that is, $(3^k - 1)/2$. It's exact for $k \le 3$ and then falls behind: $44 > 40$ and $160 > 121$.

## Why it's true

Schur's theorem is a corollary of Ramsey's theorem for triangles. Suppose $1, \dots, n$ is $k$-coloured. Build the complete graph on vertices $0, 1, \dots, n$ and give the edge $\{i, j\}$ the colour of $|i - j|$. If $n + 1$ is at least the Ramsey number $R_k(3)$, some triangle $a < b < c$ has all three edges the same colour. Then $x = b - a$, $y = c - b$ and $z = c - a$ have the same colour and $x + y = z$. So $S(k) \le R_k(3) - 2$, and the standard bound $R_k(3) \le \lfloor e \cdot k! \rfloor + 1$ gives $S(k) \le \lfloor e \cdot k! \rfloor - 1$. For $k = 2$ that is exactly $4$.

So $S(k)$ sits somewhere between roughly $3^k$ and $k!$. Narrowing that gap is a hard open problem, and it is tied to the growth rate of $R_k(3)$.

## I re-ran the small cases

I encoded "a $k$-colouring of $1, \dots, n$ with no monochromatic $x + y = z$" as a Boolean satisfiability problem: one variable per number and colour, a clause saying each number gets a colour, a clause forbidding each triple in each colour, and $1$ fixed to the first colour. I gave it to an off-the-shelf SAT solver (CaDiCaL) for growing $n$.

| $k$ | largest $n$ found | $n + 1$ proved impossible in |
|---|---|---|
| 1 | 1 | instant |
| 2 | 4 | instant |
| 3 | 13 | instant |
| 4 | 44 | 18.5 seconds |

The solver's colouring of $1, \dots, 44$, which I checked against every triple with a separate script:

- 1, 5, 8, 15, 17, 21, 24, 28, 31, 37, 40, 44
- 9, 11, 12, 16, 19, 29, 33, 34, 36
- 2, 6, 7, 10, 18, 22, 23, 26, 27, 35, 38, 39, 43
- 3, 4, 13, 14, 20, 25, 30, 32, 41, 42

The value $S(4) = 44$ was first established by computer in the early 1960s by Leonard Baumert, published with Solomon Golomb in 1965. Today it takes a laptop about twenty seconds. $S(5)$ is a different story. The lower bound $160$ comes from a colouring Exoo found in 1994. Heule's 2017 paper proves that $1, \dots, 161$ can't be 5-coloured. The raw encoding is hopeless for an off-the-shelf solver, so the paper splits the search into a huge number of subproblems and checks the resulting certificate with a formally verified proof checker. Secondary sources put the certificate at about two petabytes. The paper also counts the good 5-colourings of $1, \dots, 160$: $2{,}447{,}113{,}088$ of them. For $S(6)$ the best known lower bound is $536$ (Fredricksen and Sweet, 2000), and nobody expects an exact value from the same method soon.

## Why it's worth knowing

- **It's where Schur started.** Schur's goal was Fermat's Last Theorem modulo primes: for each $m$, the congruence $x^m + y^m \equiv z^m \pmod p$ has solutions with $xyz \not\equiv 0$ for every large enough prime $p$. Colour each nonzero residue by its coset of the subgroup of $m$-th powers, apply the theorem, and you're done. So the obvious "check it mod $p$" attack on Fermat can never work.
- **It's the first theorem of arithmetic Ramsey theory.** Van der Waerden's theorem on arithmetic progressions (1927) and Rado's theorem on which linear equations are "partition regular" grew directly out of it. $x + y = z$ is the simplest equation Rado's criterion covers.
- **It's a good Putnam-style warm-up.** The Ramsey proof above is two lines once you see the graph. Showing by hand that $14$ can't be 3-coloured is a solid hour's exercise in case analysis.
- **It's a model computer-assisted proof.** $S(5)$ is one of the cleanest examples of a theorem with a fully checked but humanly unreadable proof, alongside the Boolean Pythagorean triples problem that Heule also settled.

## Read more

The construction, the Ramsey argument and the computation above are my own. The facts about $S(5)$, Exoo's bound, the history of $S(4)$ and $S(6)$, the colouring count and the certificate size come from search summaries of the pages below. I couldn't open arXiv or Heule's page from where I wrote this, so I've stated those facts as the paper reports them.

- M. J. H. Heule, [Schur Number Five](https://arxiv.org/abs/1711.08076), arXiv:1711.08076. Published at [AAAI-18](https://ojs.aaai.org/index.php/AAAI/article/view/12209).
- Heule's [project page for the proof](https://www.cs.utexas.edu/~marijn/Schur/).
- [Schur's theorem](https://en.wikipedia.org/wiki/Schur%27s_theorem) on Wikipedia, for the Fermat application and the related theorems of van der Waerden and Rado.
- H. Fredricksen and M. M. Sweet, [Symmetric sum-free partitions and lower bounds for Schur numbers](https://www.combinatorics.org/ojs/index.php/eljc/article/download/v7i1r32/pdf), *Electron. J. Combin.* 7 (2000), #R32.
- OEIS [A045652](https://oeis.org/A045652), the Schur numbers, with references.
