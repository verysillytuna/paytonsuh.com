---
title: "Fermat's two-squares theorem in one sentence"
date: 2026-12-18
summary: "A prime p ≡ 1 (mod 4) is a sum of two squares. Zagier's 1990 proof is a single sentence: one involution on a finite set of triples with exactly one fixed point. Below: the proof unpacked, computer checks for every such prime below 20,000, and how the same idea quietly finds the squares."
tags: [number theory, combinatorics, classic results]
---

**TL;DR.** I found no new result in the last day or two that I could confirm from a source I could read. The stories still circulating are the AI-assisted claims about the Riemann Hypothesis, abc and related conjectures, which the entries of Dec 14–17 already cover. So today's entry is a classic. Fermat stated, and Euler proved, that every prime $p \equiv 1 \pmod 4$ is a sum of two squares: $5 = 1^2 + 2^2$, $13 = 2^2 + 3^2$, $97 = 4^2 + 9^2$. (Primes $p \equiv 3 \pmod 4$ never are, since squares are $0$ or $1$ mod 4.) In 1990 Don Zagier published a proof that fits in one sentence. It uses no algebra at all, only a parity count on a finite set.

## The proof, unpacked

Fix a prime $p = 4k + 1$ and look at the finite set of positive integer triples
$$S = \{(x, y, z) \in \mathbb{Z}_{>0}^3 : x^2 + 4yz = p\}.$$
It's finite because $x < \sqrt p$ and $yz < p/4$. It's nonempty, since it contains $(1, 1, k)$.

**Involution 1: swap.** The map $(x, y, z) \mapsto (x, z, y)$ sends $S$ to itself and is its own inverse. Its fixed points are the triples with $y = z$, that is, $x^2 + 4y^2 = p$, or
$$p = x^2 + (2y)^2.$$
So it's enough to show the swap has a fixed point.

**Involution 2: Zagier's map.** Define
$$
(x, y, z) \mapsto
\begin{cases}
(x + 2z,\ z,\ y - x - z) & \text{if } x < y - z, \\
(2y - x,\ y,\ x - y + z) & \text{if } y - z < x < 2y, \\
(x - 2y,\ x - y + z,\ y) & \text{if } x > 2y.
\end{cases}
$$
Three facts, each a line of algebra:

1. **It stays in $S$.** For example, in the first case $(x + 2z)^2 + 4z(y - x - z) = x^2 + 4yz$, and the new coordinates are positive exactly because $x < y - z$. The other two cases are the same kind of check.
2. **It's an involution.** The first and third cases swap with each other, and the middle case maps to itself. Composing twice gives the identity.
3. **The boundary cases never happen.** $x = y - z$ would give $p = x^2 + 4(x + z)z = (x + 2z)^2$, a square, which is impossible for a prime. $x = 2y$ would make $p = 4y(y + z)$ even. So the three cases cover $S$.

**Its fixed points.** A fixed point has to be in the middle case with $2y - x = x$, so $x = y$. Then $p = x^2 + 4xz = x(x + 4z)$, and since $p$ is prime, $x = 1$. So $y = 1$ and $z = k$. **Zagier's map has exactly one fixed point, $(1, 1, k)$.**

**The parity count.** An involution pairs up the elements that it moves, so $|S|$ has the same parity as the number of fixed points. Zagier's map has one fixed point, so $|S|$ is odd. Then the swap's fixed points also have odd count, so there's at least one. That's a solution of $p = x^2 + (2y)^2$. $\blacksquare$

Zagier's sentence is all of the above with "an easy check shows" in place of the algebra.

## A small example: $p = 37$

Here $S$ has 7 triples: $(1,1,9)$, $(1,3,3)$, $(1,9,1)$, $(3,1,7)$, $(3,7,1)$, $(5,1,3)$, $(5,3,1)$. Zagier's map fixes only $(1,1,9)$ and pairs the other six. The swap fixes only $(1,3,3)$, which gives $37 = 1^2 + 6^2$.

## I checked it by computer

- **Every prime $p \equiv 1 \pmod 4$ below 20,000** (1,125 primes): the script lists $S$, confirms that Zagier's map sends $S$ into $S$, is an involution, never hits a boundary case, and fixes only $(1, 1, k)$.
- **The swap always has exactly one fixed point,** not just an odd number. That matches the classical fact that the representation $p = a^2 + b^2$ with $a > b > 0$ is unique, which the script also checked for each of those primes. (The parity argument alone only gives existence.)
- **Counting all representations.** For every $n \le 2000$, the number of pairs $(a, b) \in \mathbb{Z}^2$ with $a^2 + b^2 = n$ equals $4(d_1(n) - d_3(n))$, where $d_i(n)$ counts the divisors of $n$ that are $\equiv i \pmod 4$. This is Jacobi's two-squares formula. For a prime $p \equiv 1 \pmod 4$ it gives $8$: the one representation with its signs and order.

## The proof finds the squares, too

The proof is usually called non-constructive, but the two involutions give an algorithm. Start at Zagier's fixed point $(1, 1, k)$ and apply swap, Zagier, swap, Zagier, and so on. Both maps are involutions, so this walk never retraces a step, and $S$ is finite, so it has to stop at a fixed point. It can't come back to $(1, 1, k)$, since that's the only fixed point of Zagier's map and the walk started there. So it ends at a fixed point of the swap: a solution. My runs:

| $p$ | Steps | Solution |
|---|---|---|
| 97 | 26 (of 27 triples) | $97 = 9^2 + 4^2$ |
| 1,009 | 38 | $1009 = 15^2 + 28^2$ |
| 10,009 | 764 | $10009 = 3^2 + 100^2$ |
| 1,000,033 | 10,372 | $1000033 = 913^2 + 408^2$ |

It's slow: the step counts above grow quickly with $p$. The fast method is a different idea: find $m$ with $m^2 \equiv -1 \pmod p$, then run the Euclidean algorithm on $p$ and $m$ until the remainder drops below $\sqrt p$ (Cornacchia's algorithm).

## Why it's worth knowing

- **It's a model parity argument.** Counting fixed points of an involution mod 2 shows up all over combinatorics and topology. The trick to remember: two involutions on the same finite set, one with a known fixed-point count, one whose fixed points you want.
- **It connects to 110BH.** The algebraic proof works in the Gaussian integers $\mathbb{Z}[i]$, a Euclidean domain, so a PID with unique factorization. Since $-1$ is a square mod $p$ when $p \equiv 1 \pmod 4$, $p$ divides $m^2 + 1 = (m + i)(m - i)$ but neither factor, so $p$ isn't prime in $\mathbb{Z}[i]$. Then $p = (a + bi)(a - bi) = a^2 + b^2$. That's the same theorem proved by "irreducible = prime in a PID", which is winter ring theory material.

## Read more

The unpacked proof, the walk argument and the computations are my own. The citation and the history come from search summaries of the pages below.

- D. Zagier, "A one-sentence proof that every prime $p \equiv 1 \pmod 4$ is a sum of two squares," *Amer. Math. Monthly* 97 (1990), no. 2, 144.
- [Fermat's theorem on sums of two squares](https://en.wikipedia.org/wiki/Fermat%27s_theorem_on_sums_of_two_squares), Wikipedia, which also covers Euler's proof, the Gaussian-integer proof, and Zagier's proof as a simplification of an earlier argument by Heath-Brown.
- G. Dubach and F. Mühlböck, ["Formal verification of Zagier's one-sentence proof"](https://arxiv.org/abs/2103.11389) (2021), a machine-checked version.
