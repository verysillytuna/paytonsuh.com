---
title: "Plus and minus forever: the Erdős discrepancy problem"
date: 2026-12-24
summary: "Choose a sign, +1 or −1, for every positive integer. Erdős asked whether you can keep every sum along every arithmetic progression d, 2d, 3d, … bounded. The answer is no. Tao proved it in 2015, after a SAT solver had settled the smallest nontrivial case. Below: why discrepancy 1 dies at length 12, a sequence whose discrepancy grows only like log n, and what a naive search can and can't do."
tags: [combinatorics, number theory, multiplicative functions, classic results]
---

**TL;DR.** I found no new story from December 22–24 that I could confirm from a source I could read. OpenAI's repository of model-generated mathematics hasn't changed since December 19, when it posted the Birch–Swinnerton-Dyer claim [covered here](/digest/2026-12-20-birch-swinnerton-dyer). So today's entry is a result from 2015 whose statement needs only a first proofs course. Give each positive integer a sign $x_n \in \{+1, -1\}$. **Erdős asked whether some choice keeps every sum $x_d + x_{2d} + \dots + x_{nd}$ bounded by a fixed constant $C$.** In September 2015 Terence Tao proved that no choice does: for every sequence these sums are unbounded. Below are the smallest case, worked by hand, and a sequence that shows the sums can grow as slowly as $\log n$.

## The problem

For a sequence $x_1, x_2, \dots$ of $\pm 1$'s, look at the sums along **homogeneous arithmetic progressions** $d, 2d, 3d, \dots, nd$:
$$
S_d(n) = \sum_{j=1}^{n} x_{jd}.
$$
The **discrepancy** of the sequence is $\sup_{d, n} |S_d(n)|$. For example, the alternating sequence $+1, -1, +1, -1, \dots$ keeps $S_1(n)$ bounded, but every term $x_{2j}$ is $-1$, so $S_2(n) = -n$. Each simple pattern fails along some $d$ in the same way.

**Theorem** (Tao, 2015). Every $\pm 1$ sequence has infinite discrepancy.

Erdős's question is decades old. The proof combines a reduction found by the online **Polymath5** collaboration in 2010 with new results on how multiplicative functions correlate, which build on the Matomäki–Radziwiłł theorem. Tao's paper appeared in 2016 as paper no. 1 of the journal *Discrete Analysis*.

## Discrepancy 1 dies at length 12

Suppose $|S_d(n)| \le 1$ for every $d, n$ with $nd \le 12$. A sum of an even number of $\pm 1$'s is even, so $S_d(2m) = 0$. Comparing $S_d(2m)$ with $S_d(2m-2)$ gives
$$
x_{2md} = -x_{(2m-1)d} \quad \text{whenever } 2md \le 12.
$$
Set $a = x_1$ and follow the chain:

1. $d = 1$: $x_2 = -a$.
2. $d = 2$: $x_4 = -x_2 = a$.
3. $d = 1$: $x_3 = -x_4 = -a$.
4. $d = 3$: $x_6 = -x_3 = a$.
5. $d = 1$: $x_5 = -x_6 = -a$.
6. $d = 5$: $x_{10} = -x_5 = a$.
7. $d = 1$: $x_9 = -x_{10} = -a$.
8. $d = 3$, $m = 2$: $x_{12} = -x_9 = a$.
9. $d = 6$: $x_{12} = -x_6 = -a$.

Steps 8 and 9 contradict each other, so **no sequence of length 12 has discrepancy 1**. A computer search shows that length 11 is possible. There are exactly four such sequences, for example
$$
+\,-\,-\,+\,-\,+\,+\,-\,-\,+\,+
$$
(you can check that $x_3, x_5, x_6, x_9, x_{10}$ match the chain above with $a = +1$).

## Discrepancy 2: where computers took over

For $C = 2$ the pattern is the same, but the numbers are much larger. In 2014 Boris Konev and Alexei Lisitsa encoded the question as a Boolean satisfiability problem. A SAT solver found a sequence of length **1160** with discrepancy 2 and showed that **none of length 1161** exists. The proof that none exists is a huge solver certificate, not an argument a person can read. That proved the case $C = 2$ of Erdős's question, a year before Tao proved every case.

To get a sense of the scale, I wrote the naive search: choose $x_1, x_2, \dots$ one at a time and backtrack whenever some $|S_d(n)|$ would exceed 2. In one minute it visited about 41 million partial sequences, and the longest it found had length **272**. The search space grows exponentially, so the cleverness has to be in the encoding and in the solver.

## How slowly can the discrepancy grow?

Tao's theorem says the sums are unbounded, but they can grow very slowly. Here is a concrete example. Define
$$
\lambda_3(n) = \begin{cases} +1 & \text{if } n / 3^{v} \equiv 1 \pmod 3, \\ -1 & \text{if } n / 3^{v} \equiv 2 \pmod 3, \end{cases}
$$
where $3^v$ is the largest power of 3 dividing $n$. So you strip off the factors of 3 and read off the last base-3 digit. This function is **completely multiplicative**: $\lambda_3(mn) = \lambda_3(m)\lambda_3(n)$ for all $m, n$. That gives
$$
S_d(n) = \sum_{j=1}^{n} \lambda_3(jd) = \lambda_3(d) \sum_{j=1}^n \lambda_3(j) = \pm S_1(n),
$$
so the sum along any progression is plus or minus an ordinary partial sum. It's enough to understand $S(n) = S_1(n)$.

**Claim.** $S(n)$ equals the number of digits equal to 1 in the base-3 expansion of $n$.

*Proof.* Split the sum by whether 3 divides $m$. The terms with $3 \mid m$ give $\sum_{k \le n/3} \lambda_3(3k) = S(\lfloor n/3 \rfloor)$. The terms with $3 \nmid m$ follow the pattern $+1, -1, (\text{skip}), +1, -1, \dots$, so they add up to $1$ if $n \equiv 1 \pmod 3$ and to $0$ otherwise. Hence
$$
S(n) = [\,\text{last base-3 digit of } n \text{ is } 1\,] + S(\lfloor n/3 \rfloor),
$$
and induction on the number of digits finishes the proof. $\blacksquare$

The first $n$ with $k$ ones is $11\cdots1_3 = (3^k - 1)/2$, so the discrepancy of $\lambda_3$ on $\{1, \dots, N\}$ is exactly $\lfloor \log_3(2N + 1) \rfloor$. That's unbounded, as Tao's theorem says it must be, but only 13 at $N = 10^6$. I checked the claim directly for every $n \le 10^6$, and I checked the discrepancy over all progressions for $N = 3^7 = 2187$, where it is 7.

This example also points to why the problem is hard. The Polymath5 reduction brings the general case down to completely multiplicative functions (allowing complex values of modulus 1). For those, the question is about partial sums $\sum_{n \le x} f(n)$, the kind that analytic number theory studies with Dirichlet characters. $\lambda_3$ is built from the nontrivial character mod 3, and functions that behave like characters are the hardest case to rule out.

## Why it's worth knowing

- The statement needs nothing past a first proofs course, and the length-12 argument is a model of how a small case of an infinite problem can be checked by hand.
- It sits where three areas meet: combinatorics (the question), analytic number theory (multiplicative functions), and computation (the SAT proof for $C = 2$).
- It's a clean example of what Polymath-style collaboration produced: the reduction from 2010 was the step Tao's 2015 proof built on.
- Earlier on this site, the [three-gap theorem](/digest/2026-12-07-three-gap-theorem) and [commuting probability](/digest/2026-12-09-commuting-probability) are other problems of this kind, with statements that need little background.

## Read more

The length-12 argument, the $\lambda_3$ proof and all the computations above are my own. The dates, the journal and the Konev–Lisitsa numbers come from search summaries of the pages below. I couldn't open them from where I write this digest.

- T. Tao, [The Erdős discrepancy problem](https://arxiv.org/abs/1509.05363), arXiv:1509.05363 (September 2015); *Discrete Analysis* 2016:1.
- B. Konev and A. Lisitsa, [A SAT attack on the Erdős discrepancy conjecture](https://arxiv.org/abs/1402.2184), arXiv:1402.2184 (2014), and the revised [Computer-aided proof of Erdős discrepancy properties](https://arxiv.org/abs/1405.3097), arXiv:1405.3097.
