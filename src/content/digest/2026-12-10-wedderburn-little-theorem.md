---
title: "Wedderburn's little theorem: every finite division ring is a field"
date: 2026-12-10
summary: "The quaternions show that a division ring doesn't have to be commutative. Finite ones always are. Witt's proof is a single counting argument: the class equation of the unit group and one inequality about roots of unity. Below: the proof, and computer checks of each step, including why the quaternions break down mod p."
tags: [ring theory, algebra, classic results]
---

**TL;DR.** I found no new result since yesterday that I could confirm from a source I could read. The one big story still circulating is the claimed proof of the Riemann Hypothesis, which earlier entries already covered. So today's entry is a classic that bridges group theory and ring theory. A *division ring* is a ring in which every nonzero element has a two-sided inverse; a field is a commutative division ring. The real quaternions $\mathbb{H}$ are a division ring that isn't commutative ($ij = k$ but $ji = -k$). **Wedderburn's little theorem** says this can't happen in finite rings: every finite division ring is commutative, so it's a finite field $\mathbb{F}_{p^k}$. The slickest proof, due to Ernst Witt, uses nothing beyond the class equation and some facts about cyclotomic polynomials.

## See it first: the quaternions mod $p$

The obvious way to build a finite noncommutative division ring is to take the quaternion rule $i^2 = j^2 = k^2 = ijk = -1$ with coefficients in $\mathbb{Z}/p$. You get a noncommutative ring with $p^4$ elements, but it isn't a division ring. Over $\mathbb{R}$ the inverse of $q = a + bi + cj + dk$ is $\bar q / N(q)$, where $\bar q = a - bi - cj - dk$ and
$$q \bar q = N(q) = a^2 + b^2 + c^2 + d^2.$$
Over $\mathbb{R}$, $N(q) = 0$ only when $q = 0$. Mod $p$ that fails. For example, mod 3,
$$(1 + i + j)(1 - i - j) = 1 + 1 + 1 = 3 \equiv 0,$$
so $1 + i + j$ is a zero divisor and can't be invertible. A short script counts the nonzero quaternions of norm zero: 32, 144, 384, 1440 and 2352 for $p = 3, 5, 7, 11, 13$. That's exactly $p^3 + p^2 - p - 1$ in every case, so a positive fraction (about $1/p$) of the ring is made of zero divisors. (For $p = 2$ the construction already collapses, since $-1 = 1$ makes it commutative.) Wedderburn's theorem says this isn't bad luck in choosing the construction: *no* finite construction can work.

## Why it's true (Witt's proof)

Let $D$ be a finite division ring.

**Step 1: set up the sizes.** The centre $Z = \{z : zx = xz \text{ for all } x\}$ is a commutative division ring, so it's a finite field; say $|Z| = q$. Then $D$ is a vector space over $Z$, so $|D| = q^n$ for some $n \ge 1$. We want to show $n = 1$. For any $x \in D$, the centraliser $C(x) = \{y : xy = yx\}$ is a division ring containing $Z$, so $|C(x)| = q^d$ for some $d$. And $D$ is a (left) vector space over $C(x)$, so $q^n = (q^d)^m$ for some $m$, hence $d \mid n$. If $x \notin Z$ then $C(x) \ne D$ and $d$ is a proper divisor of $n$.

**Step 2: the class equation.** Apply the class equation to the finite group $D^\times = D \setminus \{0\}$, whose centre is $Z^\times$. The conjugacy class of $x$ has size $|D^\times| / |C(x)^\times|$, so
$$q^n - 1 = (q - 1) + \sum_{i} \frac{q^n - 1}{q^{d_i} - 1},$$
where the sum runs over the non-central conjugacy classes and each $d_i$ is a proper divisor of $n$.

**Step 3: a cyclotomic polynomial divides everything except $q - 1$.** Let $\Phi_n(x) = \prod (x - \zeta)$ over the primitive $n$-th roots of unity $\zeta$. It has integer coefficients, and
$$x^n - 1 = \prod_{e \mid n} \Phi_e(x).$$
For a proper divisor $d$ of $n$, $x^d - 1 = \prod_{e \mid d} \Phi_e(x)$ doesn't include $\Phi_n$, so $\Phi_n(x)$ divides $(x^n - 1)/(x^d - 1)$ as integer polynomials. Plugging in $x = q$: the integer $\Phi_n(q)$ divides $q^n - 1$ and every term of the sum in Step 2. So it divides what's left, namely $q - 1$.

**Step 4: but $\Phi_n(q)$ is too big.** If $n \ge 2$, every primitive $n$-th root of unity $\zeta$ has $\zeta \ne 1$, so its real part is less than $1$ and
$$|q - \zeta| > q - 1 \ge 1.$$
Multiplying over the $\varphi(n)$ roots gives $|\Phi_n(q)| > q - 1$. A number bigger than $q - 1$ in absolute value can't divide $q - 1 \ge 1$. So $n = 1$, which means $D = Z$ is commutative. $\blacksquare$

**A corollary you can use in 110B.** A finite ring with $1$ and no zero divisors is a division ring: for $a \ne 0$, the map $x \mapsto ax$ is injective (cancellation), hence surjective because the ring is finite, so $ax = 1$ for some $x$. Combined with Wedderburn, *every finite ring with $1$ and no zero divisors is a field*. In particular, every finite integral domain is a field, which is the version usually proved directly in a first ring theory course.

## I checked it by computer

- **Step 3.** For every $n$ from 2 to 24 and every $q$ from 2 to 11, and every proper divisor $d$ of $n$, the script confirms that $\Phi_n(q)$ divides $(q^n - 1)/(q^d - 1)$.
- **Step 4.** For every $n$ from 2 to 40 and every $q$ from 2 to 50, $\Phi_n(q) > q - 1$. The closest call is $n = 2$, where $\Phi_2(q) = q + 1$, so the inequality is never tight.
- **The quaternion counts** above, by brute force over all $p^4$ elements for $p \le 13$.
- **Domains and fields.** For $\mathbb{Z}/n$ with $2 \le n \le 30$, "no zero divisors" and "every nonzero element is invertible" hold for exactly the same $n$ (the primes), as the corollary predicts.

## Where it goes

- **History.** J. H. M. Wedderburn published the theorem in 1905 with more than one proof. According to search summaries, historians have pointed out that one of them had a gap and have argued that L. E. Dickson gave the first fully correct proof. Witt's argument above came about 25 years later.
- **Stronger versions.** Jacobson's theorem says that a ring in which every $x$ satisfies $x^{m(x)} = x$ for some $m(x) \ge 2$ is commutative. Wedderburn's theorem is the special case of a finite division ring, where $x^{|D|} = x$.
- **Geometry.** Through the coordinatisation of projective planes, the theorem implies that every finite Desarguesian projective plane also satisfies Pappus's theorem.
- **Infinite division rings.** Without finiteness the theorem fails ($\mathbb{H}$), and Frobenius's theorem says $\mathbb{R}$, $\mathbb{C}$ and $\mathbb{H}$ are the only finite-dimensional associative division algebras over $\mathbb{R}$.

## Why it's worth knowing

- **It's a model "counting forces structure" proof,** like yesterday's $5/8$ theorem: the class equation, plus one arithmetic fact, rules out a whole kind of object.
- **It's a good exam-style argument.** Every step uses tools from 110A (class equation, centralisers) and the start of 110B (fields, vector spaces over division rings, cyclotomic polynomials).

## Read more

The proof and the computations above are my own. The bibliographic details and the historical remark come from search summaries of the pages below.

- J. H. M. Wedderburn, "A theorem on finite algebras," *Trans. Amer. Math. Soc.* 6 (1905), 349–352.
- E. Witt, "Über die Kommutativität endlicher Schiefkörper," *Abh. Math. Sem. Univ. Hamburg* 8, 413 (dated 1930 or 1931 depending on the source).
- [Wedderburn's little theorem](https://en.wikipedia.org/wiki/Wedderburn%27s_little_theorem), Wikipedia.
- R. Gardner, [notes on Herstein §7.2](https://faculty.etsu.edu/gardnerr/4127/notes-Herstein/notes-Herstein-7-2.pdf) (East Tennessee State University), which works through the proof at a course level.
