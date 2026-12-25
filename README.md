# Arc Reversal and Two Strict Gaps in Unicast Index Coding

**Yinfei Yan**  
School of Mathematical Sciences, Nankai University  
Working manuscript · 25 December 2026 · 48 pages

[Read the paper](Arc_Reversal_and_Two_Strict_Gaps.pdf) · [Download the PDF](https://github.com/Yinfei-Yan/arc-reversal-index-coding-paper/releases/download/v0.1.0/Arc_Reversal_and_Two_Strict_Gaps-citation-update.pdf) · [Release v0.1.0](https://github.com/Yinfei-Yan/arc-reversal-index-coding-paper/releases/tag/v0.1.0)

## Abstract

We study the effect of arc reversal and vertex deletion on the zero-error broadcast rate of unicast index coding with independent messages of equal length. Reversing all arcs preserves the optimal linear rate at every block length over every finite field. On a nine-vertex graph, 3563 broadcast bits suffice for 826 bits per message, whereas the reversed graph has optimal broadcast rate $13/3$ and requires at least 3580 bits at that message length. This separation answers a question of Baber and coauthors on asymptotic guessing numbers. We also construct strongly connected graphs on $14m+7$ vertices for every positive integer $m$. The Shannon lower bound is $6m+2$, and the optimal vector linear rate exceeds it by $1/(3m+2)$ over every finite field. The unrestricted rate divides this interval into two gaps, each greater than 30 percent of its length. Deleting any one receiver and its message leaves the Shannon bound unchanged and makes it attainable by a scalar linear code over any field. We prove these results by realizing conditional entropy constraints in a unicast graph, tracking subspace intersections and conditional copies along a sequence of triangles, and constructing nonlinear codes from sum–difference projections.

## Main theorems

Write $D^{\mathsf T}$ for the graph obtained by reversing every arc of $D$. The notation $\beta$, $\beta_{\mathrm{Sh}}$, and $\beta_{\mathrm{lin}}^{\mathbb F}$ denotes the optimal zero-error broadcast rate, the Shannon lower bound, and the optimal vector linear rate over $\mathbb F$, respectively. The asymptotic guessing number is $\gamma(D)=|V(D)|-\beta(D)$.

### Theorem 1. Reversal asymmetry

For the strongly connected nine-vertex graph $G_1$ in Table II, a zero-error code with 826 bits per message and at most 3563 broadcast bits exists. Over every finite field,

$$
\beta(G_1)\leq\frac{3563}{826}<\frac{13}{3}
=\beta(G_1^{\mathsf T})=\beta_{\mathrm{Sh}}(G_1^{\mathsf T})=\beta_{\mathrm{lin}}^{\mathbb F}(G_1).
$$

Consequently $\gamma(G_1)>\gamma(G_1^{\mathsf T})=14/3$. At the same message length the reversed graph requires at least 3580 broadcast bits.

*Statement on page 2. Proof in Sections II–III.*

### Theorem 2. Two strict gaps and single-vertex deletion

For every integer $m\geq 1$, the graph $D=\mathcal H_m$ is strongly connected and has $14m+7$ vertices. Write $b_m=6m+2$ and $L_m=3m+2$. Set $\kappa_1=12$ and $\kappa_m=8m+5$ for $m\geq2$. For every finite field $\mathbb F$,

$$
\mathrm{MAIS}(D)=\beta_{\mathrm{Sh}}(D)=b_m,\qquad
\mathrm{mr}_{\mathbb F}(D)=b_m+1,
$$

$$
\beta(D)=b_m+\frac{\theta_m}{L_m},\qquad
\beta_{\mathrm{lin}}^{\mathbb F}(D)=b_m+\frac{1}{L_m},
$$

$$
\frac{3}{8}<\frac{L_m}{\kappa_m}\leq\theta_m
\leq\frac{L_m\log(4/3)}{\log((4/3)(1+2^m+4^m))}<\frac{7}{10}.
$$

The linear optimum is attained, and every attaining block length is divisible by $L_m$. For every vertex $v$ and each $`J\in\{D-v,D^{\mathsf T}-v\}`$,

$$
\mathrm{MAIS}(J)=\beta_{\mathrm{Sh}}(J)=\beta(J)
=\beta_{\mathrm{lin}}^{\mathbb F}(J)=\mathrm{mr}_{\mathbb F}(J)=b_m.
$$

Here $\mathrm{MAIS}$ is the maximum size of an acyclic induced subgraph and $\mathrm{mr}_{\mathbb F}$ is scalar minrank. The scalar minrank formulas for the full graph and its single-vertex deletions also hold over infinite fields.

*Statement on page 3. Proof in Sections IV–VII and Appendices A–C.*

### Theorem 3. Exact rates after reversal

For every integer $t\geq1$, the graph $G_t$ is strongly connected and has $3+6t+\binom{t}{2}$ vertices. Over every finite field,

$$
\beta_{\mathrm{Sh}}(G_t)=2t+2,
$$

$$
\beta_{\mathrm{Sh}}(G_t^{\mathsf T})=\beta(G_t^{\mathsf T})
=\beta_{\mathrm{lin}}^{\mathbb F}(G_t^{\mathsf T})
=\beta_{\mathrm{lin}}^{\mathbb F}(G_t)=2t+\frac{7}{3}.
$$

For $D=G_1,G_2,\mathcal H_1$, the respective reversed rates are $13/3$, $19/3$, and $41/5$, and

$$
\beta_{\mathrm{Sh}}(D)<\beta(D)<\beta(D^{\mathsf T})
=\beta_{\mathrm{Sh}}(D^{\mathsf T})=\beta_{\mathrm{lin}}^{\mathbb F}(D).
$$

For $D=G_1,\mathcal H_1$, deleting any vertex $v$ gives $\beta(D-v)=\beta(D^{\mathsf T}-v)=\beta_{\mathrm{Sh}}(D)$.

*Statement on page 4. Proof in Section VIII and Appendices D–E.*

## PDF verification

The current PDF updates Section VI-C and reference [30] to cite Theorem 1 of [*Ingleton Violations in Translated Parallelograms and Weighted Sum–Difference Projections*](https://github.com/Yinfei-Yan/ingleton-weighted-projections-paper/releases/tag/v0.1.0). The original v0.1.0 PDF remains available on the release page.

SHA-256 of the current PDF

    daf3de17cbe6b38c89793c3e9b1090bbcc61c1f319ef12e274432b4c0fe1166d  Arc_Reversal_and_Two_Strict_Gaps.pdf

Copyright © 2026 Yinfei Yan. All rights reserved.
