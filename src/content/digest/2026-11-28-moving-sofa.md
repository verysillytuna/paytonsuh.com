---
title: "The moving sofa, two years after Baek's preprint"
date: 2026-11-28
summary: "What is the largest area that can be carried around a right-angled corner in a hallway of width 1? Gerver's 1992 sofa (area about 2.2195) was conjectured optimal, and in November 2024 Jineon Baek posted a proof that it is. Two years on, the proof is reported to be under review at the Annals."
tags: [geometry, optimization, open problems]
---

**TL;DR.** Nothing new in the last day or two that this digest hasn't already covered (the Riemann hypothesis claim had three entries, Nov 21–23). So here is a recent result with a round anniversary. Tomorrow is two years since Jineon Baek posted *Optimality of Gerver's Sofa* (arXiv, Nov 29, 2024). It claims to settle Moser's 1966 **moving sofa problem**: Gerver's 18-piece sofa, of area about $2.2195$, is the largest. As of the latest reports it is still under peer review (at the *Annals of Mathematics*, according to news coverage), so it is a claim, not yet a refereed theorem.

## The problem

A hallway of width $1$ turns a right-angled corner. A *sofa* is a connected planar shape that can be moved by rigid motions (translations and rotations) from one arm of the L to the other without leaving the hallway. **What is the largest possible area of a sofa?** Leo Moser asked this in 1966. The largest area is called the *sofa constant*.

## Easy lower bounds

- **A unit square** slides to the corner and then down the other arm. Area $1$.
- **A half-disk of radius 1**, flat side against the outer wall, rotates about the inner corner. Area $\pi/2 \approx 1.571$.
- **Hammersley's sofa (1968).** Cut the half-disk in two and push the quarter-disks apart by a $1 \times \tfrac{4}{\pi}$ rectangle. A half-disk of radius $\tfrac{2}{\pi}$, cut out of the bottom of the rectangle, gives room to clear the corner. The area is

$$\underbrace{\tfrac{\pi}{2}}_{\text{two quarter-disks}} + \underbrace{\tfrac{4}{\pi}}_{\text{rectangle}} - \underbrace{\tfrac12 \pi \bigl(\tfrac{2}{\pi}\bigr)^2}_{\text{cut-out}} = \frac{\pi}{2} + \frac{2}{\pi} \approx 2.2074.$$

Checking that it really goes around the corner is a good exercise. As it turns through angle $t$, the shape has to fit inside the region where the two arms overlap, and the half-disk cut-out is exactly what clears the inner corner. Why $\tfrac{4}{\pi}$? With a cut-out of radius $r$ and a rectangle of width $2r$, the area is $\tfrac{\pi}{2} + 2r - \tfrac{\pi}{2}r^2$, which is largest at $r = \tfrac{2}{\pi}$.

## Gerver's sofa

Gerver (1992) found a sofa bounded by 18 analytic curve pieces, of area about $2.21953$, slightly larger than Hammersley's. He showed it satisfies the local conditions an optimal sofa must satisfy, and conjectured it is optimal. Romik (2018) found closed-form equations for its boundary and a related "ambidextrous" sofa for a hallway with two turns.

## Upper bounds

Hammersley also proved that no sofa has area larger than $2\sqrt{2} \approx 2.83$. Kallus and Romik (2018) brought that down to $2.37$ with a computer-assisted method, which looks at only finitely many rotation angles and solves the resulting simpler problem by branch and bound. Before the 2024 proof, the gap was $[2.2195,\ 2.37]$.

## Baek's claim

Baek's preprint (first version Nov 29, 2024; the version cited in coverage runs to about 100–119 pages) proves that Gerver's sofa has the largest area. According to the search summaries of the coverage, it does not use the computer search that people expected any proof to need. An earlier 2024 paper of his proved a conditional upper bound of $1 + \pi^2/8 \approx 2.2337$ for sofas of a restricted kind.

If the proof is right, the sofa constant is Gerver's number, about $2.2195$, and no simpler closed form is known.

## Why look at it

- Hammersley's computation is calculus: maximize $\tfrac{\pi}{2} + 2r - \tfrac{\pi}{2}r^2$.
- The problem sounds like a puzzle. Its proof is a long piece of real analysis and convex geometry.
- The **ambidextrous** version, for a hallway that turns both left and right, is still open. Romik's candidate there has area about $1.6450$.

## Read more

Everything here beyond the Hammersley computation, which I checked by hand, comes from search summaries of the pages below. The arXiv, Wikipedia and Quanta pages weren't reachable from where I wrote this, so I haven't quoted them.

- J. Baek, [Optimality of Gerver's sofa](https://arxiv.org/abs/2411.19826) (arXiv:2411.19826, preprint).
- J. Baek, [A conditional upper bound for the moving sofa problem](https://arxiv.org/abs/2406.10725) (arXiv:2406.10725).
- Y. Kallus and D. Romik, [Improved upper bounds in the moving sofa problem](https://arxiv.org/abs/1706.06630) (arXiv:1706.06630; *Adv. Math.* 340 (2018), 960–982).
- *Quanta Magazine*, [The largest sofa you can move around a corner](https://www.quantamagazine.org/the-largest-sofa-you-can-move-around-a-corner-20250214/) (Feb 14, 2025).
