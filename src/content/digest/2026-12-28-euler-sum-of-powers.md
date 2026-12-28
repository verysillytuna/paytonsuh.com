---
title: "Four fifth powers make a fifth power: Euler's sum of powers conjecture"
date: 2026-12-28
summary: "Euler guessed that a k-th power can't be a sum of fewer than k positive k-th powers. A two-line computer paper refuted it for fifth powers in 1966, and Elkies refuted it for fourth powers in 1988. The identities, a congruence argument that explains why the quartic counterexample is so large, my own search for fifth-power examples, and what is still open."
tags: [number theory, diophantine equations, computation, classic results]
---

**TL;DR.** I found no new story from December 27–28 that I could confirm from a source I could read. OpenAI's repository of model-generated mathematics still stops at its December 25 update, [covered yesterday](/digest/2026-12-27-bsd-leading-coefficient). So today's entry is a classic that ended the way many conjectures may end now: by a computer. Euler guessed that a $k$-th power can never be a sum of fewer than $k$ positive $k$-th powers. It is false for $k = 5$:
$$
27^5 + 84^5 + 110^5 + 133^5 = 144^5,
$$
and false for $k = 4$:
$$
95800^4 + 217519^4 + 414560^4 = 422481^4 .
$$
For every $k \ge 6$ it is still open.

## The conjecture

Fermat's Last Theorem says $a^k + b^k = c^k$ has no solution in positive integers for $k \ge 3$: a $k$-th power is never a sum of *two* $k$-th powers. Euler proposed a generalization (in 1769, according to reference summaries; I couldn't read his paper): for $k \ge 3$, the equation
$$
a_1^k + a_2^k + \dots + a_n^k = b^k
$$
has no solution in positive integers with $n < k$. For $k = 3$ this is just Fermat for cubes, which Euler himself worked on. For $k = 4$ it says no fourth power is a sum of three fourth powers; for $k = 5$, no fifth power is a sum of four fifth powers; and so on.

## Fifth powers: a two-line paper

In 1966 L. J. Lander and T. R. Parkin ran a direct search on a CDC 6600 and found the identity above. Their note in the *Bulletin of the AMS* is famous for its length: the identity and a sentence.

I repeated a small version of the search. Writing the equation as $a^5 + b^5 = e^5 - d^5 - c^5$ and storing all sums $a^5 + b^5$ in a table cuts the work from four nested loops to three. Over all $e \le 400$, the script finds exactly two solutions with $a \le b \le c \le d$:
$$
(27, 84, 110, 133;\ 144) \quad\text{and}\quad (54, 168, 220, 266;\ 288),
$$
the second being twice the first. So Lander and Parkin's example is the only primitive one with $e \le 400$. Primitive examples are rare: the next one I know of, which I checked by machine but can't source to a page I read, is
$$
55^5 + 3183^5 + 28969^5 + 85282^5 = 85359^5 .
$$

## Fourth powers: why it took until 1988

Three fourth powers summing to a fourth power turned out to exist too, but much larger. A congruence argument shows why small examples are impossible and how much structure any solution needs. Here it is in full.

Suppose $a^4 + b^4 + c^4 = d^4$ with $\gcd(a,b,c,d) = 1$.

**Modulo 16.** An odd $x$ has $x^2 \equiv 1 \pmod 8$, so $x^4 \equiv 1 \pmod{16}$; an even $x$ has $x^4 \equiv 0 \pmod{16}$. So every fourth power is $0$ or $1 \bmod 16$. The left side is then $0, 1, 2$ or $3 \bmod 16$, and the right side is $0$ or $1$.

- If $d$ is even, the left side must be $0 \bmod 16$, so $a, b, c$ are all even, and all four numbers share the factor 2. That contradicts primitivity.
- So $d$ is odd, and exactly one of $a, b, c$ is odd.

**Modulo 5.** By Fermat's little theorem, $x^4 \equiv 1 \pmod 5$ when $5 \nmid x$, and $x^4 \equiv 0$ otherwise. The same argument runs again:

- If $5 \mid d$, then $a, b, c$ are all divisible by 5, contradicting primitivity.
- So $5 \nmid d$, and exactly two of $a, b, c$ are divisible by 5.

So in any primitive solution, two of the three terms on the left are even, two are multiples of 5, and the right side is odd and prime to 5. In both examples below, the two even terms are exactly the two multiples of 5, so each is a multiple of 10 and the left side has two terms ending in 0. Pushing the same idea to higher powers of 2 and 5 (and to other primes) forces more divisibility.

**Elkies (1988).** Noam Elkies broke the case by geometry rather than brute force. Dividing by $d^4$ turns a solution into a rational point on the surface
$$
r^4 + s^4 + t^4 = 1 .
$$
Elkies used the geometry of this surface (it is covered by a family of elliptic curves) to produce rational points on it, and showed there are infinitely many primitive solutions. His first example was
$$
2682440^4 + 15365639^4 + 18796760^4 = 20615673^4 .
$$
**Frye (1988).** Shortly after, Roger Frye ran an exhaustive search on a Connection Machine and found the smallest solution, the one in the TL;DR: $95800^4 + 217519^4 + 414560^4 = 422481^4$. Reference summaries say it is the only solution with all numbers below one million. I couldn't recheck that bound (it needs a real search), but I did check the identity and the divisibility pattern. $95800 = 2^3 \cdot 5^2 \cdot 479$ and $414560 = 2^5 \cdot 5 \cdot 2591$ are the even multiples of 5, and $217519$ and $422481$ are odd and prime to 5, exactly as the argument predicts.

## What is still open

- **$k \ge 6$.** No counterexample is known for any $k \ge 6$. Nobody has a proof that none exists either.
- **The Lander–Parkin–Selfridge conjecture** (1967, per reference summaries) is the modern replacement. If $\sum_{i=1}^{m} a_i^k = \sum_{j=1}^{n} b_j^k$ with the two sides not the same numbers rearranged, then $m + n \ge k$. Euler's version is the case $n = 1$. The known examples for $k = 4$ ($m + n = 4$) and $k = 5$ ($m + n = 5$) sit exactly on that bound.
- **Fourth powers, structurally.** The surface $r^4 + s^4 + t^4 = 1$ is a K3 surface. Rational points on K3 surfaces are a live research area, and Elkies' argument is a standard example of how the geometry of a surface produces solutions to a single equation.

## Why it's worth knowing

- **A conjecture can be wrong for 200 years.** Euler's guess looked like a natural extension of Fermat, and small cases offered no warning. The counterexamples are large enough that only systematic search or new geometry could find them.
- **Congruences as a search tool.** The mod 16 and mod 5 argument above is a standard contest move (Putnam problems on sums of powers often reduce to it), and here it also tells a search where to look.
- **Meet in the middle.** Splitting $a^5 + b^5 + c^5 + d^5 = e^5$ into two halves and matching them through a table is the same trick that makes many computational searches feasible.

**What I checked.** By script, with exact integer arithmetic: all four identities on this page; the full list of fifth-power solutions with $e \le 400$; the residues of fourth powers mod 16 and mod 5; and the factorizations in Frye's solution. The congruence argument is written out in full above.

**Sources.** Lander and Parkin, "Counterexample to Euler's conjecture on sums of like powers," *Bull. Amer. Math. Soc.* 72 (1966), p. 1079, [free at ams.org](https://www.ams.org/bull/1966-72-06/S0002-9904-1966-11654-3/). Elkies, "On $A^4 + B^4 + C^4 = D^4$," *Math. Comp.* 51 (1988), 825–835, [doi:10.1090/S0025-5718-1988-0930224-9](https://doi.org/10.1090/S0025-5718-1988-0930224-9). I couldn't open either from this network. The dates, the CDC 6600 and Connection Machine details and the uniqueness claim for Frye's solution come from search summaries of reference articles. Every identity and the congruence argument were checked by me.
