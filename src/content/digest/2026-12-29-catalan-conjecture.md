---
title: "8 and 9: Catalan's conjecture and Mihăilescu's theorem"
date: 2026-12-29
summary: "8 and 9 are the only consecutive perfect powers. Catalan stated it in 1844 and Mihăilescu proved it in 2002. The history, a complete proof of Lebesgue's 1850 case (no perfect power is one more than a square), my own search for close perfect powers up to 10^12, and Pillai's open generalization."
tags: [number theory, diophantine equations, gaussian integers, classic results]
---

**TL;DR.** I found no new story from December 28–29 that I could confirm from a source I could read, so today's entry is a classic. $8 = 2^3$ and $9 = 3^2$ are consecutive integers that are both perfect powers. Catalan conjectured in 1844 that they are the only such pair: the equation
$$
x^p - y^q = 1, \qquad x, y \ge 1,\ p, q \ge 2,
$$
has the single solution $3^2 - 2^3 = 1$. Preda Mihăilescu proved it in 2002, using cyclotomic fields. Below is the history, a complete proof of the oldest case, and a computer search for near misses.

## A century and a half of partial results

- **1738, Euler.** The only solution of $x^2 - y^3 = 1$ in positive integers is $x = 3,\ y = 2$. Catalan's conjecture has the same shape, with arbitrary exponents.
- **1844, Catalan.** He stated the general claim in Crelle's journal, at first as a theorem without proof.
- **1850, V.-A. Lebesgue.** No solutions with $q = 2$: a perfect power is never one more than a square. This is the proof written out below.
- **1965, Ko Chao.** No solutions with $p = 2$ other than $3^2 - 2^3$: a square is one more than a perfect power only for $9 = 8 + 1$. After this, only odd prime exponents $p, q \ge 3$ were left.
- **1976, Tijdeman.** Using Baker's lower bounds for linear forms in logarithms, he showed there are only finitely many solutions, all below an explicit bound. The bound was far too large to search.
- **2002, Mihăilescu.** He settled the remaining case $p, q \ge 3$ with an argument about units in cyclotomic fields. It was published in 2004 in Crelle's journal, the same journal where Catalan had posed the problem 160 years earlier.

Two expository accounts are worth knowing. Yuri Bilu's [AMS *Bulletin* survey](https://www.ams.org/journals/bull/2004-41-01/S0273-0979-03-00993-5) explains Mihăilescu's proof. Martin Klazar's [*Catalan's conjecture is Mihăilescu's theorem*](https://arxiv.org/abs/2601.14900) (January 2026) grew out of lecture notes for a course on the conjecture. It aims to be complete and self-contained, filling in the steps Mihăilescu's paper takes for granted. Its early chapters do the elementary cases, including Euler's.

## Lebesgue's theorem, in full

**Theorem (Lebesgue, 1850).** If $n \ge 2$, then $x^n = y^2 + 1$ has no solution in positive integers.

*Reduction to a prime exponent.* Let $p$ be a prime factor of $n$ and put $X = x^{n/p}$, so $X^p = y^2 + 1$. If $p = 2$, then $X^2 - y^2 = 1$, which forces $y = 0$. So assume $p$ is an odd prime.

*Parity.* A square is $0$ or $1 \bmod 4$, so $y^2 + 1$ is $1$ or $2 \bmod 4$. If $X$ were even, $X^p$ would be $0 \bmod 4$. So $X$ is odd, and then $y$ is even.

*Factor in the Gaussian integers.* In $\mathbb{Z}[i]$,
$$
(y + i)(y - i) = X^p .
$$
The two factors are coprime. A Gaussian prime $\pi$ dividing both divides their difference $2i = -i(1+i)^2$, so $\pi$ is an associate of $1 + i$. Then $2 = N(1+i)$ divides $N(y + i) = y^2 + 1 = X^p$, which is odd. $\mathbb{Z}[i]$ has unique factorization, so two coprime elements whose product is a $p$-th power are each a unit times a $p$-th power. The units $\pm 1, \pm i$ are themselves $p$-th powers when $p$ is odd ($i = i^p$ if $p \equiv 1 \bmod 4$, and $i = (-i)^p$ if $p \equiv 3 \bmod 4$), so the unit can be absorbed:
$$
y + i = (a + bi)^p \quad \text{for some integers } a, b .
$$
Taking norms gives $X = a^2 + b^2$.

*Compare imaginary parts.* Expanding by the binomial theorem, the odd-$k$ terms are the imaginary ones, and $i^k = (-1)^{(k-1)/2}\, i$ for odd $k$:
$$
1 = \operatorname{Im}(a + bi)^p = \sum_{k \text{ odd}} (-1)^{(k-1)/2} \binom{p}{k} a^{p-k} b^k .
$$
Every term on the right is divisible by $b$, so $b = \pm 1$. Then $b^k = b$ for odd $k$, and
$$
\sum_{k \text{ odd}} (-1)^{(k-1)/2} \binom{p}{k} a^{p-k} = b = \pm 1 .
$$
Also $X = a^2 + 1$ is odd, so $a$ is even, and $a \ne 0$ (otherwise $y + i = (\pm i)^p = \pm i$ and $y = 0$).

*A 2-adic contradiction.* The $k = p$ term is $(-1)^{(p-1)/2} = \pm 1$. Move it to the right and write the other terms with $p - k = 2m$, $m \ge 1$:
$$
\sum_{m = 1}^{(p-1)/2} \pm \binom{p}{2m} a^{2m} \;=\; \pm 1 - (-1)^{(p-1)/2} \;\in\; \{0, 2, -2\} .
$$
The left side is divisible by $a^2$, hence by 4, so it equals $0$. Now compare powers of 2. Let $v(\cdot)$ be the exponent of 2 and $v(a) = s \ge 1$. From $\binom{p}{2m} = \binom{p}{2} \cdot \frac{2}{2m(2m-1)} \binom{p-2}{2m-2}$,
$$
v\!\left(\tbinom{p}{2m}\right) \ge v\!\left(\tbinom{p}{2}\right) + 1 - v(2m) = v\!\left(\tbinom{p}{2}\right) - v(m).
$$
So for $m \ge 2$ the $m$-th term has
$$
v\!\left(\tbinom{p}{2m} a^{2m}\right) \ge v\!\left(\tbinom{p}{2}\right) - v(m) + 2ms \;>\; v\!\left(\tbinom{p}{2}\right) + 2s = v\!\left(\tbinom{p}{2} a^2\right),
$$
because $2(m-1)s \ge 2(m-1) > \log_2 m \ge v(m)$. So the $m = 1$ term, which is nonzero, has strictly fewer factors of 2 than every other term, and the sum can't be $0$. This contradiction proves the theorem. $\blacksquare$

The whole argument uses unique factorization in $\mathbb{Z}[i]$, a norm, and a valuation count. Mihăilescu's proof of the case $p, q \ge 3$ starts from the same idea, factoring $x^p - 1$ over the $p$-th roots of unity. There unique factorization can fail, which is why that case took another 150 years.

## Near misses

Catalan's conjecture is about gaps of 1. To see what the other small gaps look like, I listed all 1,010,195 perfect powers up to $10^{12}$ and recorded every pair of *consecutive* perfect powers that differ by at most 10:

| gap | pairs up to $10^{12}$ |
|---|---|
| 1 | $8 = 2^3,\ 9 = 3^2$ |
| 2 | $25 = 5^2,\ 27 = 3^3$ |
| 3 | $125 = 5^3,\ 128 = 2^7$ |
| 4 | $4, 8$; $\ 32, 36$; $\ 121, 125$ |
| 5 | $27, 32$ |
| 6 | none |
| 7 | $9, 16$; $\ 32761 = 181^2,\ 32768 = 2^{15}$ |
| 8 | $97336 = 46^3,\ 97344 = 312^2$ |
| 9 | $16, 25$; $\ 216, 225$; $\ 64000 = 40^3,\ 64009 = 253^2$ |
| 10 | $2187 = 3^7,\ 2197 = 13^3$ |

Almost every close pair is small. Beyond $10^5$, no two perfect powers up to $10^{12}$ are within 10 of each other. The same script also confirms Lebesgue's theorem in this range: no perfect power up to $10^{12}$ is one more than a positive square.

## What is still open

- **Pillai's conjecture** (1936). For each fixed $k \ge 1$, the equation $x^p - y^q = k$ with $p, q \ge 2$ has only finitely many solutions. Equivalently, the gaps between consecutive perfect powers tend to infinity. Mihăilescu's theorem is the case $k = 1$. Pillai's conjecture is not known for any $k \ge 2$. It would follow from the abc conjecture.
- **Gap 6.** No two perfect powers up to $10^{12}$ differ by 6 (consecutive or not). Whether 6 is ever such a difference is open.

## Why it's worth knowing

- **Gaussian integers as a contest tool.** Factoring $y^2 + 1$ as $(y + i)(y - i)$ and using unique factorization is a standard move for Diophantine equations, and Lebesgue's argument is a clean model of it.
- **Valuations finish proofs.** The last step shows a sum can't vanish because one term has strictly fewer factors of 2 than all the others. The same trick shows, for example, that the harmonic numbers $1 + \frac12 + \dots + \frac1n$ are never integers for $n \ge 2$.
- **Where unique factorization fails.** The gap between Lebesgue's proof and Mihăilescu's is the gap between $\mathbb{Z}[i]$ and cyclotomic rings without unique factorization. That gap is a good way into algebraic number theory and class groups.

**What I checked.** By script, with exact integer arithmetic: the list of all perfect powers up to $10^{12}$, the gap table, and that none of them is one more than a positive square. The proof of Lebesgue's theorem is written out in full above. The dates come from Bilu's survey listing and from search summaries of Klazar's paper and of reference articles.
