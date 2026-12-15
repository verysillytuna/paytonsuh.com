---
title: "Singmaster's conjecture: why 3003 is the record"
date: 2026-11-30
summary: "Every number t > 1 appears in Pascal's triangle at least twice, and 3003 appears eight times. Singmaster conjectured in 1971 that there is a fixed upper bound on the number of appearances. It is still open, but a 2021 paper settles it away from the edges of the triangle."
tags: [combinatorics, number theory, binomial coefficients, open problems]
---

**TL;DR.** The last few days' news is still the Riemann hypothesis claim, which this digest covered on Nov 21, 22, 23 and 29. So today is an open problem that fits Putnam week. Any $t > 1$ appears in Pascal's triangle at least twice, as $\binom{t}{1}$ and $\binom{t}{t-1}$. David Singmaster conjectured in 1971 that the number of appearances is **bounded by an absolute constant**. The most anyone has found is eight, by $3003$. The conjecture is open, but in 2021 Matomäki, Radziwiłł, Shao, Tao and Teräväinen proved it away from the edges of the triangle.

## The record holder

$$
3003 = \binom{3003}{1} = \binom{78}{2} = \binom{15}{5} = \binom{14}{6},
$$

and each of these has a mirror image $\binom{n}{n-m}$, which makes eight. You can check the middle two by hand: $78 \cdot 77/2 = 3003$, and $\binom{15}{5} = \binom{14}{5} + \binom{14}{4} = 2002 + 1001$.

I searched every binomial coefficient up to $10^{12}$. Seven numbers appear at least six times: $120$, $210$, $1540$, $3003$, $7140$, $11628$ and $24310$. Only $3003$ appears eight times.

## Why the count is at most logarithmic

Write $N(t)$ for the number of appearances. Away from the edges, take $t = \binom{n}{m}$ with $2 \le m \le n/2$. Then $t \ge \binom{2m}{m} \ge 2^m$, so $m \le \log_2 t$. For a fixed $m$, $\binom{n}{m}$ is strictly increasing in $n$, so at most one $n$ works. Counting mirror images and the two edge entries gives

$$
N(t) \le 2 + 2\log_2 t .
$$

That simple argument is all the conjecture needs to beat. The best unconditional bound reported in the literature is Daniel Kane's from 2007, $N(t) = O\!\left(\frac{\log t \,\log\log\log t}{(\log\log t)^3}\right)$. That is better than $\log t$, but nowhere near a constant.

## Infinitely many sixes

The count can't go to $1$ or $2$ only: infinitely many numbers appear at least six times. They come from solutions of $\binom{n+1}{k+1} = \binom{n}{k+2}$. Writing $F_j$ for the Fibonacci numbers, take

$$
n = F_{2i+2}F_{2i+3} - 1, \qquad k = F_{2i}F_{2i+3} - 1 .
$$

For $i = 1$ this gives $n = 14$, $k = 4$, and $\binom{15}{5} = \binom{14}{6} = 3003$ again. I checked the identity by computer for $i = 1, \dots, 4$. The next case is $\binom{104}{39} = \binom{103}{40} = 61218182743304701891431482520$. So the open question is whether $N(t)$ stays bounded, and if it does, whether the bound is $8$ or a little more. Singmaster suggested the true maximum might be 10 or 12.

## The 2021 result

Matomäki, Radziwiłł, Shao, Tao and Teräväinen fix $\varepsilon > 0$ and look at the **interior** of the triangle,

$$
\exp\!\big((\log n)^{2/3+\varepsilon}\big) \le m \le n - \exp\!\big((\log n)^{2/3+\varepsilon}\big).
$$

For $t$ large enough in terms of $\varepsilon$, they show that $\binom{n}{m} = t$ has at most four solutions there, at most two in each half of the triangle. So Singmaster's conjecture now comes down to the thin **boundary region** where $m$ is small compared with $n$. That region is where $\binom{78}{2}$ and the other small-$m$ entries live, and nobody knows how to handle it yet.

## Read more

The computations above I did myself. Everything else comes from search summaries of the pages below; arXiv and Wikipedia weren't reachable from where I wrote this.

- K. Matomäki, M. Radziwiłł, X. Shao, T. Tao and J. Teräväinen, [Singmaster's conjecture in the interior of Pascal's triangle](https://arxiv.org/abs/2106.03335) (arXiv:2106.03335, 2021).
- T. Tao's announcement of the paper on his blog ([feed copy](https://tagteam.harvard.edu/hub_feeds/3899/feed_items/3064010)).
- [Singmaster's conjecture](https://en.wikipedia.org/wiki/Singmaster%27s_conjecture) on Wikipedia, for the history and Kane's bound.
- K. Regan and R. Lipton, [Finding patterns in ancient objects](https://cse.buffalo.edu/~regan/tmp/wsingmaster.html) (blog draft on the conjecture).
