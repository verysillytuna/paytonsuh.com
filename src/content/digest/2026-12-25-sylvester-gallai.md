---
title: "Some line has exactly two: the Sylvester–Gallai theorem"
date: 2026-12-25
summary: "Put finitely many points in the plane, not all on one line. Then some line passes through exactly two of them. A short proof by minimal distance, the configurations that come closest to failing (exactly n/2 such lines), and nine points in the complex plane where the theorem breaks."
tags: [combinatorics, discrete geometry, projective geometry, classic results]
---

**TL;DR.** I found no new story from December 23–25 that I could confirm from a source I could read. OpenAI's repository of model-generated mathematics still stops at its December 19 update, [covered here](/digest/2026-12-20-birch-swinnerton-dyer). So today's entry is a classic you can prove in a paragraph. **Take finitely many points in the plane, not all on one line. Then some line contains exactly two of them.** Sylvester posed this in 1893. It was first proved about fifty years later, and the cleanest proof, by L. M. Kelly, uses nothing but the shortest distance. It also leads to a question that was settled only in 2013: how few such lines can there be?

## The statement

Let $P$ be a finite set of points in the real plane, not all collinear. A line through two or more points of $P$ is **ordinary** if it contains exactly two of them.

**Theorem** (Sylvester–Gallai). $P$ spans at least one ordinary line.

The condition "not all collinear" is needed: if every point is on one line, that line is the only one spanned.

## Kelly's proof

Look at every pair $(p, \ell)$ where $\ell$ is a line spanned by $P$ and $p \in P$ is a point not on $\ell$. Such pairs exist because $P$ isn't collinear, and there are finitely many. Choose the pair with the **smallest distance** from $p$ to $\ell$. We claim $\ell$ is ordinary.

Suppose instead that $\ell$ contains three points of $P$. Drop the perpendicular from $p$ to $\ell$, with foot $q$. Two of the three points lie on the same side of $q$ (one may equal $q$). Call them $a$ and $b$, with $a$ between $q$ and $b$, or $a = q$.

Then the line $pb$ is spanned by $P$, and $a$ is not on it. The distance from $a$ to the line $pb$ is less than the distance from $p$ to $\ell$. Indeed, distance to the line $pb$ shrinks linearly as you slide from $q$ to $b$, so the distance from $a$ to $pb$ is at most the distance from $q$ to $pb$. That is the altitude of the right triangle $pqb$ from its right angle, which is shorter than the leg $pq$. That contradicts the choice of $(p, \ell)$, so $\ell$ has exactly two points. $\blacksquare$

The proof uses distance and order on a line, so it is about the real plane. That matters below.

## How few ordinary lines?

Once one ordinary line exists, it is natural to ask how many there must be when $|P| = n$. The bounds grew over the twentieth century:

| Year | Authors | At least this many ordinary lines |
|---|---|---|
| 1944 | Gallai | $1$ |
| 1958 | Kelly–Moser | $3n/7$ |
| 1993 | Csima–Sawyer | $6n/13$ (for $n > 7$) |
| 2013 | Green–Tao | $n/2$ for all large $n$ |

*Table 1: lower bounds for the number of ordinary lines spanned by $n$ non-collinear points.*

The $n/2$ bound was conjectured by Dirac and Motzkin. Green and Tao proved it for $n$ larger than some absolute constant, in "On sets defining few ordinary lines" ([arXiv:1208.4714](https://arxiv.org/abs/1208.4714); *Discrete & Computational Geometry*, 2013). Their paper also describes the sets with few ordinary lines: they are close to examples built from cubic curves. Two small sets do worse than $n/2$:

- **Seven points:** a triangle, the midpoints of its sides, and its centroid. These span 9 lines and only **3** are ordinary, below $7/2$. This is also the case where Kelly–Moser's $3n/7$ is exact.
- **Thirteen points:** a configuration attributed to Crowe and McKee has 6 ordinary lines, which is where Csima–Sawyer's $6n/13$ is exact.

**Why $n/2$ can't be improved.** For even $n = 2m$, take the $m$ vertices of a regular $m$-gon and add the $m$ points at infinity in the directions of its sides and diagonals (equivalently, in the projective plane, the directions perpendicular to $\pi k/m$ for $k = 0, \dots, m-1$). Every chord between two vertices passes through the point at infinity in its own direction, so it has three points. The only ordinary lines are the $m$ tangent lines to the circle at the vertices. So there are exactly $n/2$ ordinary lines. (This is a projective configuration; a projective transformation moves it into the ordinary plane without changing which points are collinear.) I checked the counts by computer: the triangle example gives 3, and this construction gives exactly $m$ ordinary lines for every $m$ from 3 to 15.

## Where it fails: the complex plane

Kelly's proof needs distances and betweenness, and over the complex numbers the theorem is false. The nine **inflection points** of the cubic curve $x^3 + y^3 + z^3 = 0$ in the complex projective plane are

$$
(0 : 1 : -\omega^k), \quad (-\omega^k : 0 : 1), \quad (1 : -\omega^k : 0), \qquad k = 0, 1, 2,
$$

where $\omega = e^{2\pi i/3}$. They are not collinear, yet **every line through two of them passes through a third**. They span 12 lines, each with exactly three points (the **Hesse configuration**). I checked this by computer, along with the fact that all nine points lie on the cubic. The same pattern appears over the field with three elements: in the affine plane $\mathbb{F}_3^2$, the nine points have the property that any two determine a line with exactly three points, because $a$, $b$ and $-a-b$ are always collinear there.

So the Sylvester–Gallai theorem really is a fact about the real numbers. Over $\mathbb{C}$ a weaker statement survives: Kelly proved in 1986 that a finite set of points in complex space with no ordinary line must lie in a plane.

## Why it's worth knowing

- The theorem shows up in incidence geometry, in combinatorial proofs, and in theoretical computer science, where versions over $\mathbb{C}$ and over finite fields are used to study codes and algebraic circuits.
- Kelly's proof is a model of the **extremal principle**: pick the smallest counterexample and show that something smaller exists. It is useful for Putnam-style problems.
- The Green–Tao result shows how one paragraph can lead to a hard modern theorem: describing the near-extremal configurations takes cubic curves and their group law.

**Sources.** Green and Tao, [arXiv:1208.4714](https://arxiv.org/abs/1208.4714). The dates and bounds in Table 1, and the Crowe–McKee example, are taken from search summaries of that paper and of the Csima–Sawyer paper ([doi:10.1007/BF02189318](https://doi.org/10.1007/BF02189318)). The proof, the $n/2$ construction and the Hesse configuration were checked by me directly.
