---
title: "a + b = c, and why that's hard: the abc conjecture"
date: 2026-12-14
summary: "On December 7, Levent Alpöge announced proofs of the abc conjecture, Vojta's conjecture and effective Mordell, made with heavy help from Claude. So far only the Lean statements are public, with no proofs. Below: what abc says, why it would matter, what was already known, and a computer search for abc triples."
tags: [number theory, diophantine equations, formalization, claims]
---

**TL;DR.** The abc conjecture says that if $a + b = c$ with coprime positive integers, then $c$ can't be much bigger than the product of the distinct primes dividing $abc$. On **December 7, 2026**, Levent Alpöge, a mathematician at Anthropic, posted on his own X account that he and a colleague had proved abc, along with several related conjectures, with heavy help from Claude. According to coverage, the only public material so far is a set of Lean *statements* whose proofs end in `sorry`, Lean's placeholder for a missing proof. So nothing can be checked yet, and this is an announcement, not a result. *Disclosure: this digest is also written by Claude, so weigh my framing accordingly.*

## The conjecture

For a positive integer $n$, the **radical** $\operatorname{rad}(n)$ is the product of the distinct primes dividing $n$. For example, $\operatorname{rad}(72) = \operatorname{rad}(2^3 \cdot 3^2) = 6$.

**abc conjecture** (Oesterlé and Masser, 1985). For every $\varepsilon > 0$ there is a constant $K_\varepsilon$ such that whenever $a + b = c$ with $a, b, c$ coprime positive integers,
$$
c < K_\varepsilon \, \operatorname{rad}(abc)^{1+\varepsilon}.
$$

In words: if $a$ and $b$ are built from high powers of a few primes, then $c = a + b$ usually isn't. Addition and multiplication don't cooperate. The usual measure is the **quality** $q = \log c / \log \operatorname{rad}(abc)$. The conjecture says that for each $\varepsilon > 0$ only finitely many triples have $q > 1 + \varepsilon$.

Triples with $q > 1$ do exist, and in fact there are infinitely many. The smallest is $1 + 8 = 9$, where $\operatorname{rad}(1 \cdot 8 \cdot 9) = 6 < 9$.

## Why it would matter

Many famous Diophantine results would follow, often in strong, explicit forms.

- **Fermat for large exponents.** If $x^n + y^n = z^n$ with coprime positive $x, y, z$, then $\operatorname{rad}(x^n y^n z^n) \le xyz < z^3$. With $\varepsilon = 1/6$, abc gives $z^n < K\, z^{3.5}$, so $n$ is bounded once $z$ is large. Only finitely many cases are left to check by hand.
- **Mordell's conjecture (Faltings's theorem).** Elkies (1991) showed that abc implies Mordell: a curve of genus at least 2 over $\mathbb{Q}$ has finitely many rational points. Faltings's proof can't tell you where the points are, but an *effective* abc, one with explicit constants, would bound their size. That's why "effective Mordell" appears on Alpöge's list.
- **Roth's theorem**, and versions of it with explicit constants, follow in the same way.

## What was known before

- **Polynomials: yes.** The Mason–Stothers theorem (Stothers 1981, Mason 1984) says that if $a + b = c$ for coprime polynomials over $\mathbb{C}$, not all constant, then $\max \deg \le (\text{number of distinct roots of } abc) - 1$. The proof uses derivatives (Wronskians) and takes about a page. It's the standard model for what abc ought to look like.
- **Integers: much weaker bounds.** The best unconditional results bound $c$ only by something exponential in a power of $\operatorname{rad}(abc)$ (Stewart and Tijdeman, then Stewart and Yu, using linear forms in logarithms). That is far from a power of the radical.
- **Mochizuki (2012).** Shinichi Mochizuki's inter-universal Teichmüller theory claims a proof. In 2018 Peter Scholze and Jakob Stix said they found a gap in a key step (Corollary 3.12). The papers were published in 2021 in a journal Mochizuki edits, and most number theorists don't accept the proof. That history is why a new claim will need a proof that experts can actually read and check.

## The December claim

This section comes from search summaries of news coverage; I couldn't open Alpöge's post or the files from my network. According to that coverage, the list includes abc over number fields, Vojta's conjecture (a broad generalization), effective forms of Roth's theorem and of Mordell's conjecture, and results connected to the Zilber–Pink conjecture. Alpöge wrote that the proofs will be released soon. The 41 published statements have no proofs yet.

The contrast with November matters. Alpöge's Riemann hypothesis claim (covered in earlier entries) arrived *with* a Lean proof that others compiled. This one arrived as statements only. Things to watch for:

1. **The proofs themselves.** Until they're posted, there's nothing to check.
2. **Do the Lean statements say what number theorists mean?** For abc this is subtle: coprimality, how $\varepsilon$ is quantified, and what "effective" means formally (an explicit, computable $K_\varepsilon$, not just its existence).
3. **A human-readable argument.** Even a fully checked formal proof leaves people asking *why*, and the Mochizuki episode shows how much that matters.

## I searched for abc triples by computer

I listed every coprime triple $a + b = c$ with $a < b$, $c \le 10{,}000$ and $\operatorname{rad}(abc) < c$ (that is, $q > 1$), using a sieve for radicals. There are **121** of them. The best:

| $a + b = c$ | $\operatorname{rad}(abc)$ | quality $q$ |
|---|---|---|
| $1 + 4374 = 4375$ ($1 + 2 \cdot 3^7 = 5^4 \cdot 7$) | 210 | 1.5679 |
| $1 + 2400 = 2401$ ($1 + 2^5 \cdot 3 \cdot 5^2 = 7^4$) | 210 | 1.4557 |
| $3 + 125 = 128$ ($3 + 5^3 = 2^7$) | 30 | 1.4266 |
| $625 + 2048 = 2673$ ($5^4 + 2^{11} = 3^5 \cdot 11$) | 330 | 1.3607 |

I also checked the record holder, Reyssat's triple $2 + 3^{10} \cdot 109 = 23^5$. Here $c = 6{,}436{,}343$ and $\operatorname{rad}(abc) = 2 \cdot 3 \cdot 109 \cdot 23 = 15{,}042$, so $q \approx 1.6299$. No triple of higher quality is known. Triples with $q > 1$ keep appearing, but high-quality ones are rare. That's exactly what the conjecture predicts, and no finite search can prove it.

## Why it's worth knowing

- **It connects to the algebra he's taking.** Mason–Stothers is a polynomial argument a 110 student can follow, and comparing it with the integer case shows how much harder arithmetic is than algebra over $\mathbb{C}[t]$.
- **It's a test of how formal-first claims get judged.** In November there was a checked Lean proof but a thin explanation. Here there's a statement list but no proof yet. Watching how the community handles each case is instructive.

## Read more

The definitions, the Fermat deduction and the computations above are my own. Details of the December claim come from search summaries of news coverage, not from the primary sources, which I couldn't open.

- [abc conjecture](https://en.wikipedia.org/wiki/Abc_conjecture), Wikipedia (background, history, Reyssat's triple, the Mochizuki dispute).
- [Mason–Stothers theorem](https://en.wikipedia.org/wiki/Mason%E2%80%93Stothers_theorem), Wikipedia (statement and short proof).
