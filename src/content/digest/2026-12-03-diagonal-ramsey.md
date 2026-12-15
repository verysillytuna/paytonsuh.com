---
title: "Ramsey numbers: the first dent in 4^k"
date: 2026-12-03
summary: "Every red-blue coloring of a big enough complete graph has a one-color clique of size k, and since 1935 the best bound on 'big enough' was about 4^k. Campos, Griffiths, Morris and Sahasrabudhe lowered the base, and the paper is now in the Annals. Plus the two classical bounds, proved in full, two days before the Putnam."
tags: [combinatorics, Ramsey theory, probabilistic method]
---

**TL;DR.** No new result from the last two days that I could confirm, so today is a recent theorem with an old core. The diagonal Ramsey number $R(k)$ is the least $n$ such that every red-blue coloring of the edges of $K_n$ has a red $K_k$ or a blue $K_k$. Since 1935 and 1947 the bounds have been $2^{k/2} \lesssim R(k) \le 4^k$. In 2023 Marcelo Campos, Simon Griffiths, Robert Morris and Julian Sahasrabudhe proved $R(k) \le (4 - \varepsilon)^k$ for a fixed $\varepsilon > 0$, the first exponential improvement on the upper bound; the paper has since appeared in the *Annals of Mathematics*. Both classical bounds fit in a paragraph each and are written out below.

## The upper bound: Erdős–Szekeres

Write $R(s,t)$ for the least $n$ forcing a red $K_s$ or a blue $K_t$. Then $R(s,t) \le R(s-1,t) + R(s,t-1)$.

*Proof.* Color $K_n$ with $n = R(s-1,t) + R(s,t-1)$ and pick a vertex $v$. Its $n - 1$ edges split into red and blue, so either at least $R(s-1,t)$ are red or at least $R(s,t-1)$ are blue. In the first case, the red neighbors of $v$ contain a blue $K_t$ (done) or a red $K_{s-1}$, which together with $v$ is a red $K_s$. The second case is symmetric. $\square$

With $R(s,2) = s$ and $R(2,t) = t$, induction gives $R(s,t) \le \binom{s+t-2}{s-1}$, so $R(k) \le \binom{2k-2}{k-1} < 4^k$. Every improvement before 2023 shaved only a subexponential factor off this.

## The lower bound: Erdős's coin flips

If $\binom{n}{k} 2^{1 - \binom{k}{2}} < 1$ then $R(k) > n$.

*Proof.* Color each edge of $K_n$ red or blue by a fair coin. A fixed $k$-set is monochromatic with probability $2 \cdot 2^{-\binom{k}{2}}$. By the union bound, the chance that some $k$-set is monochromatic is less than $1$, so some coloring has none. $\square$

Taking $n = \lfloor 2^{k/2} \rfloor$ satisfies the condition for $k \ge 3$. Nobody has exhibited an explicit coloring this good; the gap between "a random coloring works" and "here is one" is its own open problem.

## Campos–Griffiths–Morris–Sahasrabudhe

Their theorem is $R(k) \le (4 - \varepsilon)^k$ for some fixed $\varepsilon > 0$ and all large $k$. The method is a "book" algorithm: instead of stepping one vertex at a time as in the proof above, it grows a large red clique together with a large set of vertices joined in red to all of it (a *book*), and controls the red density as it goes. The lower bound base $\sqrt{2}$ has not moved since 1947.

Small values are a separate fight. $R(3) = 6$ and $R(4) = 18$ are classical, but for $R(5)$ only $43 \le R(5) \le 46$ is known; the upper bound $46$ is due to Vigleik Angeltveit and Brendan McKay (2024), by linear programming plus a large computer check. $R(5)$ is still open.

## Small cases, checked by computer

I checked these with a SAT solver (one Boolean variable per edge, one clause per forbidden clique):

- $K_5$ has exactly $12$ red-blue colorings with no one-color triangle (each is a red 5-cycle with its blue complement, and there are $5!/10 = 12$ labeled 5-cycles); $K_6$ has none. So $R(3) = 6$.
- For $R(3,4) = 9$: $K_9$ has no coloring without a red triangle or blue $K_4$. $K_8$ has $17{,}640$ such colorings, which fall into exactly $3$ isomorphism classes, red graphs with $10$, $11$ and $12$ edges; the last is the Wagner graph (an 8-cycle plus its four long diagonals).
- On $17$ vertices, color $\{a,b\}$ red when $a - b$ is a nonzero square mod $17$ (the squares are $1, 2, 4, 8, 9, 13, 15, 16$). The largest one-color clique has size $3$, which is why $R(4) > 17$.

For Saturday: the Erdős–Szekeres induction and the coin-flip argument are both standard competition tools, and "pick a vertex, look at its neighbors in the majority color" is worth having ready.

## Read more

The two proofs and the computations are my own write-up. The rest comes from search summaries of these pages; arXiv and the Annals site weren't reachable from where I wrote this.

- M. Campos, S. Griffiths, R. Morris and J. Sahasrabudhe, [An exponential improvement for diagonal Ramsey](https://arxiv.org/abs/2303.09521) (arXiv:2303.09521, March 2023); [journal version](https://annals.math.princeton.edu/2026/203-3/p04) in *Annals of Mathematics*.
- V. Angeltveit and B. McKay, [$R(5,5) \le 46$](https://arxiv.org/abs/2409.15709) (arXiv:2409.15709).
- Coverage: [Quanta Magazine](https://www.quantamagazine.org/after-nearly-a-century-a-new-limit-for-patterns-in-graphs-20230502/) (May 2023).
