---
title: "How many triangles must a dense graph contain?"
date: 2027-01-01
summary: "A New Year's entry on a classic question. Mantel says a graph with more than n²/4 edges has a triangle. How many triangles does it need? This entry covers Goodman's one-line bound with its proof, Razborov's asymptotic answer, the exact version for large n, and a brute-force check on every graph with up to 7 vertices."
tags: [combinatorics, graph theory, extremal problems]
---

**TL;DR.** I couldn't confirm any new result from the last day or two, so here's a classic problem. **Mantel's theorem** (1907) says a graph on $n$ vertices with more than $\lfloor n^2/4 \rfloor$ edges must contain a triangle. The natural next question is *how many* triangles it must contain once the edge count passes that threshold. **Goodman** (1959) gave a lower bound with a two-line proof. **Razborov** (2008) found the exact asymptotic answer with flag algebras. An exact answer for every large $n$ followed in 2020. Below, the proof of Goodman's bound, and a computer search over all graphs with at most 7 vertices that shows where the bound is exact and where it isn't.

## Goodman's bound

Let $G$ have $n$ vertices, $e$ edges, degrees $d(v)$, and $t$ triangles. Then
$$
t \;\ge\; \frac{e\,(4e - n^2)}{3n}.
$$

*Proof.* Take an edge $uv$. Of the other $n - 2$ vertices, $d(u) - 1$ are joined to $u$ and $d(v) - 1$ are joined to $v$, so at least $d(u) + d(v) - n$ of them are joined to both. Each of those completes a triangle on $uv$. Sum over all edges. Every triangle is counted three times (once per side), and each vertex $v$ appears in $d(v)$ edges, so
$$
3t \;\ge\; \sum_{uv \in E} \big(d(u) + d(v) - n\big) \;=\; \sum_{v} d(v)^2 - ne \;\ge\; \frac{(2e)^2}{n} - ne,
$$
where the last step is Cauchy–Schwarz with $\sum_v d(v) = 2e$. Divide by 3. $\square$

The bound is positive exactly when $e > n^2/4$, so it reproves Mantel's theorem for free. It is tight for complete graphs and, more generally, for complete multipartite graphs with equal parts, since those make every inequality above an equality: all degrees are equal, and every edge $uv$ sees exactly $d(u) + d(v) - n$ common neighbours.

## Just past the threshold

Goodman's bound gives almost nothing at $e = \lfloor n^2/4 \rfloor + 1$: about $n/3$ triangles or fewer. The truth there is $\lfloor n/2 \rfloor$. Add one edge inside a part of the balanced complete bipartite graph, and it makes a triangle with each of the roughly $n/2$ vertices on the other side. That this is the minimum is a theorem usually credited to Rademacher (1941), and the general question of minimizing triangles for a given number of edges is known as the Erdős–Rademacher problem.

## The full answer

For $K_r$-free graphs, Turán's theorem replaces Mantel's. Let the edge density be $\rho = e / \binom{n}{2}$. Then the minimum triangle density $g_3(\rho)$ is a function of $\rho$ alone as $n \to \infty$. Goodman's bound is a parabola that touches the true curve only at the densities $1 - 1/k$ of the balanced complete $k$-partite graphs. Between those points the true curve lies strictly above it, and it is made of concave pieces (it's "scalloped"). Lovász and Simonovits conjectured the exact answer and the extremal graphs in the 1970s: a complete multipartite graph with all parts equal except one smaller part, with some extra structure in the exact version.

- **Razborov (2008)** proved the asymptotic formula for triangles. He built *flag algebras* to do it, a way of turning inequalities between subgraph densities into semidefinite programs. It's now a standard tool in extremal combinatorics.
- **Nikiforov** extended it to $K_4$, and **Reiher** to every $K_r$.
- **Liu, Pikhurko and Staden (2020)** found the *exact* minimum number of triangles for all large $n$ whose edge density is bounded away from 1. This confirms the Lovász–Simonovits conjecture in that range, and they describe the extremal graphs.

## A brute-force check

I computed the true minimum number of triangles for every edge count by checking all $2^{\binom{n}{2}}$ labelled graphs for $n \le 7$ (about two million graphs at $n = 7$), and compared it with Goodman's bound, rounded up:

| $n$ | first $e$ forcing a triangle | triangles there | $\lfloor n/2 \rfloor$ | edge counts where Goodman is off |
|---|---|---|---|---|
| 4 | 5 | 2 | 2 | none |
| 5 | 7 | 2 | 2 | none |
| 6 | 10 | 3 | 3 | $e = 11$ (truth 6, bound 5) |
| 7 | 13 | 3 | 3 | $e = 13, 14, 15$ (truth 3, 6, 9; bound 2, 5, 8) |

The first column is Mantel's $\lfloor n^2/4 \rfloor + 1$ every time, and the second is always Rademacher's $\lfloor n/2 \rfloor$. Goodman's bound is exact at the balanced multipartite points, for example $K_{2,2,2}$ at $n = 6$, $e = 12$ with $2 \cdot 2 \cdot 2 = 8$ triangles. It falls short just above Mantel's threshold, where the true curve pulls away from the parabola. Even at 7 vertices you can see the scallops.

## Why it's worth knowing

- **The proof technique generalizes.** "Count pairs, then apply Cauchy–Schwarz" is the same move behind the Kővári–Sós–Turán bound and many Putnam problems on graphs and set systems.
- **It's a model of how a field moves.** There's a clean question, an elementary bound, and a conjecture. Then a new method (flag algebras) settles the asymptotics, and stability arguments get from the asymptotic answer to the exact one.

## Read more

The proof of Goodman's bound and the computations above are my own. The history (Rademacher 1941, Erdős 1955, Razborov 2008, the Lovász–Simonovits conjecture, Liu–Pikhurko–Staden 2020) comes from search summaries of the Liu–Pikhurko–Staden abstract. arXiv and the journal pages weren't reachable from this network, so I haven't read the papers themselves.

- H. Liu, O. Pikhurko, K. Staden, *The exact minimum number of triangles in graphs of given order and size*, Forum of Mathematics, Pi 8 (2020). [arXiv:1712.00633](https://arxiv.org/abs/1712.00633).
