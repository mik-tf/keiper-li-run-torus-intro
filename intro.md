---
title: 'How close can we pin down the longest run of one sign? `\\[1.2ex]\large\itshape`{=latex} Introductory text to The longest sign run of Keiper-Li second differences: a torus problem and its dual'
description: "An introduction, without needing equations, to pinning down the longest run of one sign among the second differences of the Li coefficients: the reader will understand the bracket between 589 and 592, the companion torus problem, and which results depend on unproved hypotheses. Version 1.0.3 corrects three statements of version 1.0.2."
author: "Michaël Perreault"
date: "2026-12-08"
format: "article"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "How close can we pin down the longest run of one sign?"
---

DOI of this text: [doi:10.5281/zenodo.24577243](https://doi.org/10.5281/zenodo.24577243)

This is an introductory text to the research paper *The longest sign run of Keiper-Li second differences: a torus problem and its dual* [[Per26]](https://doi.org/10.5281/zenodo.24517615), by the same author. The paper has the proofs and the full computations. This note has the idea. No equations are needed to follow it. It makes no claim the paper does not make, and for each claim it says whether it is proved, certified by computer with error bars, or only computed.

One caution comes first. **Every result of the paper about the actual sequence is conditional.** These results assume the Riemann hypothesis (RH), whose announced proof is described just below, and the lower bound also needs a second, unproved hypothesis about independence. The paper does not prove RH and it does not disprove it.

> **Status as of 2 December 2026:** on 20 November 2026 Alpöge announced a proof of the Riemann hypothesis, together with a Lean 4 formalization. The Lean FRO and Mathlib Initiative report that the formal proof was checked by the Lean kernel and by independent third-party checkers. It is not yet refereed: as of 2 December 2026 the proof has not been peer reviewed; a written proof of RH, following Alpöge's construction and claiming to be complete, not refereed, was posted on 27 November [[Liu26]](https://arxiv.org/abs/2611.38136), which the author of the paper has not checked. Subject to Alpöge's proof, the paper's results T1 to T5, T4$'$ and T5$'$ (its own numbering: the results on the torus problem and the upper bounds, described below) hold without assuming RH. T6, the positive density of runs of 589 in $c_n$, still needs the independence hypothesis for the zeros up to height 200000, written $\mathrm{LI}_\theta(2\cdot10^5)$, which the announced result does not supply. The statements that the longest run of $c_n$ is at least 589 and that it equals the torus value also still need the independence hypothesis. This note says neither that RH is open nor that it is proved.

# Where the earlier papers stopped

The Riemann zeta function has famous zeros, and RH says that they all lie on one straight line. A list of numbers $\lambda_1, \lambda_2, \lambda_3, \dots$, the **Li coefficients**, is computed from those zeros. Think of the list as the heights of points on a curve. The **second difference** $c_n$ measures how that curve bends at the point $n$: positive means it bends upward like a bowl, negative means it bends downward like a hill.

The first companion paper [[Per26a]](https://doi.org/10.5281/zenodo.24447746) showed that $c_n$ is positive for the first 117 steps and then changes sign, and that it changes sign again and again. The second [[Per26b]](https://doi.org/10.5281/zenodo.24486137) asked how long a stretch of one sign can be. A **run** is a maximal block of consecutive $n$ where $c_n$ has one sign. That paper showed, under RH, that no run is longer than 621 (**certified, conditional on RH**), and, under RH and an independence hypothesis on the first 1400 wave angles, that runs of 476 keep coming back (**conditional, computer-assisted**). So the longest run was somewhere between 476 and 621, with a hypothesis needed for the lower end.

The present paper narrows that gap a great deal. The question of the title is how close the two ends can be brought.

# The idea: let the waves choose their own timing

Under RH, each zero of zeta contributes one wave to $c_n$, a cosine of its own speed. The sequence $c_n$ is the sum of all the waves. At step $n$ each wave is at some phase, which is its position within its cycle, and the phases of all the waves at step $n$ are fixed numbers.

Here is the new idea. Forget for a moment that the phases at step $n$ are fixed. Let every wave start from an **arbitrary** phase instead. This is the **torus problem**: a sum of the same waves, with the same speeds and the same weights, but with free starting phases. (The word torus is the name for the space of all possible phase choices.) Every run of the real sequence is a window of this model at one particular choice of phases, so the longest run of $c_n$ is **at most** the longest window of the model. This is **proved** under RH. If the wave angles are independent of each other, a classical theorem of Weyl says the phases at step $n$ wander over all choices, and then the two are **equal** (**proved**, under RH and the independence hypothesis, called $\mathrm{LI}_\theta$).

![The bracket. Orange: the earlier lower bound, 476. Blue: the new lower bound for the torus problem, 589. Red: the new upper bound, 592. Grey: the earlier upper bound, 621. The shaded range, 589 to 592, is open. The blue and red values are certified, and carry the hypotheses described in the text.](figures/intro_fig1_bracket.png){width=84%}

The torus problem is cleaner than the original. It has a **lower side**, a search for phases that make a long window, and an **upper side**, a search for weights that prove that no long window exists. The paper works on both sides and proves how they relate.

# The upper side: no run is longer than 592 (under RH)

The upper side asks for a proof that no window of 593 steps can keep one sign. The paper gets there in two steps: first it shows that no window of 594 steps can keep one sign, then that no window of 593 can. The earlier paper used a **comb**: a handful of weights placed at the troughs of the first wave, so their positions follow the phase of that wave. Add the values of $c_n$ at the troughs, each multiplied by its weight. The earlier paper showed that this sum is always negative. A window of positive values would make it positive, a contradiction.

The paper shows first why the weights must follow the phase. It proves, assuming only RH (which the model needs), that **weights that ignore the phases certify nothing at all**: the sum, with the allowance for the unlisted zeros included, averages to a positive number over the phases, so no single choice of weights can rule out every phase choice (**proved**). Weights that are allowed to depend on the phase of the first wave do better, and the best of them correspond exactly to a relaxation of the torus problem (**proved**). That tells us what such a method can and cannot do.

The new certificate uses this. It splits the possible phases of the first wave into **48 arcs**. Each arc has its own vector (list) of weights, spread over the whole window of 594 steps. For each arc a ratio is computed, and the ratio must stay below 1 for the weights to work. The computation uses a certified list of 2000 zeros, each located with error bars, and a bound for all the others. The result is **certified, conditional on RH**: every window of 594 consecutive steps contains both a positive and a negative value, so every run is at most 593.

![The 48 arcs of the certificate. Each blue curve is the ratio for one weight vector, and it dips below the dashed line at 1 over its own stretch of phases. Neighbouring curves overlap, so together they cover every phase of the first wave. Three of the 48 arcs cross the phase 0, where the axis wraps around, so they are drawn in two pieces.](figures/intro_fig2_arcs.png){width=84%}

Only a chain of 22 of the 48 arcs is needed to cover every phase, and the smallest overlap in that chain is about $0.017$ radians. The paper notes that the cover is not tight: removing one or two vectors still works.

The paper then gains one more step with a finer split of the cases: on part of the circle it splits the phases of the first two waves into small pieces, each with its own weights. The result is again **certified, conditional on RH**: every window of 593 steps contains both a positive and a negative value, so no run is longer than 592. Two independent programs, which share no code, checked it.

# The lower side: a window of 589 (under RH and a zero count)

The lower side asks for phases that make a long window positive. The paper searches by computer for phases, and then **certifies** the result in ball arithmetic (computation with guaranteed error bars). The key is that the waves of the zeros beyond the 1400th are slow compared with the window, so one common phase choice nearly achieves their best possible effect (**proved**, the alignment lemma). The phases found give a window of 589 steps on which the sum stays positive, and the certificate checks this with a margin, the smallest value the sum takes over the window, of at least $5.472\cdot10^{-5}$.

![The certified margin for the window of 589. The blue curve is the sum along the window, with the contribution of the unlisted zeros already allowed for. It stays above the red line at zero. Its closest approach is about $5.47\cdot10^{-5}$, near step 246. The plot is drawn in double precision from a quantity that is certified in ball arithmetic.](figures/intro_fig3_margin.png){width=84%}

This is **certified, conditional on RH and on a trusted zero count** for the first 1400 zeros. The count comes from the software that locates the zeros, and the paper says plainly that it trusts that count and does not certify it. So the torus problem has value **between 589 and 592** (certified, conditional). The width of the bracket, four values, is **open**.

# From the torus back to the sequence

A run of 589 in the torus problem is not yet a run of 589 in $c_n$. The torus lets the phases be anything, and the real sequence has its phases tied to the zeros. The paper is careful about this. Under RH alone, the upper bound 592 holds for $c_n$ itself. The lower bound 589 holds for $c_n$ **only under the independence hypothesis** $\mathrm{LI}_\theta$, which is **unproved and open**, and then the longest run equals the torus value.

There is one more result about the real sequence. Under RH, the trusted zero count and the independence hypothesis for all zeros up to height $200000$, runs of 589 positive values, and of 589 negative values, occur with **positive lower density** (**conditional**, with the tail certified). The paper's explicit lower bound for that density is tiny, at least $10^{-1161089}$, so it shows that such runs keep occurring, not how often. The earlier method needs less independence, that of the first 1400 angles only, because it treats all the unlisted zeros as the worst case at every step. The paper shows that this earlier method **cannot** give a window of 534 or more, for any number of listed zeros up to 2000 (**certified**). The new result gets much further, and the price is independence of many more angles.

# What is still numerical

Searches by computer for longer windows, started from random phases, are **numerical**: they are floating point (ordinary computer arithmetic, with rounding), not proofs. In the model where the unlisted zeros are the worst case, they reach 477 for 1400 zeros and 489 for 2000. They sit below the certified limit of 533 for that model. The paper makes **no conjecture** about where in the bracket from 589 to 592 the true value lies, because it has no derivation that points to one. The paper also lists three routes that might close the gap. The first, conditioning on the phases of the first two waves, is what lowered the upper bound from 593 to 592; the other two are not done.

![What the paper establishes, and under what assumption. All results are conditional or about the model. The numerical searches are not used in any proof.](figures/intro_fig4_coverage.png){width=88%}

The paper also has a Lean 4 check. The exclusion of 534 for the earlier method is checked by the Lean kernel (the small trusted core of the proof checker) at 2000 zeros. The upper bound 593 is checked by the kernel together with 40 uses of `native_decide`, which means that the computer evaluates a finite check and the kernel trusts the evaluation. Both are checked under the hypotheses that each zero lies in its certified interval and that the stated tail bound holds. That the certified intervals lie inside the slightly larger boxes the Lean code uses is checked by a Python script when the data are generated, not in Lean. Two more things are trusted: the generated data files, and that the formula for the angle of a zero in the Lean code is the same as the paper's, which is stated and not proved in Lean. The sharper bound 592 is not checked in Lean.

# What this note does not claim

It does not prove RH and it does not disprove it, and it takes no side on the announced proof (see the note at the top).

It does not say that the independence hypothesis is true, and it does not claim to know the longest run: that stays open between 589 and 592 for the torus problem, and for $c_n$ the lower end needs the hypothesis. It does not claim a complete survey of the literature. The paper says that the bracket, the numbers 593 and 592, the duality in the form stated, and the exclusion of 534 are new to the author's knowledge, and that weak duality and the comb of weights are classical in mechanism. Related work includes Haraux on almost periodic functions, Kozma and Oravecz on iterated averaging combs, and Rubinstein and Sarnak for the route from independence to the torus.

# Where to go next

- The paper itself [[Per26]](https://doi.org/10.5281/zenodo.24517615), with the proofs, the certificates, the Lean project and the scripts.
- The companion paper on the first sign change [[Per26a]](https://doi.org/10.5281/zenodo.24447746).
- The companion paper on sign runs and the density of sign changes [[Per26b]](https://doi.org/10.5281/zenodo.24486137).
- The public code and certificates, at [github.com/mik-tf/keiper-li-run-torus](https://github.com/mik-tf/keiper-li-run-torus).

```{=latex}
\par\ifdim\dimexpr\pagegoal-\pagetotal\relax<15\baselineskip\ifdim\pagetotal>0pt\newpage\fi\fi
```

# Use of AI {-}

Claude (Anthropic) was used in November and December 2026, under the author's direction, for drafting, figures and checks.

# Read the research paper {-}

```{=latex}
\raggedright
```

The full paper, with the proofs, is *The longest sign run of Keiper-Li second differences: a torus problem and its dual*, by Michaël Perreault.

DOI: [doi:10.5281/zenodo.24517615](https://doi.org/10.5281/zenodo.24517615)

# References {-}

[Liu26] B. Liu, *On a complete written proof of the Riemann Hypothesis*, preprint, arXiv:2611.38136 (v1, 27 November 2026), not peer reviewed. [arXiv:2611.38136](https://arxiv.org/abs/2611.38136)

[Per26] M. Perreault, *The longest sign run of Keiper-Li second differences: a torus problem and its dual*, 2026, Zenodo. [doi:10.5281/zenodo.24517615](https://doi.org/10.5281/zenodo.24517615).

[Per26a] M. Perreault, *Sign changes of Keiper-Li second differences*, 2026, Zenodo. [doi:10.5281/zenodo.24447746](https://doi.org/10.5281/zenodo.24447746).

[Per26b] M. Perreault, *Sign runs and the density of sign changes of Keiper-Li second differences*, 2026, Zenodo. [doi:10.5281/zenodo.24486137](https://doi.org/10.5281/zenodo.24486137).

# Correction (v1.0.3) {#correction}

Version 1.0.2 made three statements that were not correct, and this version corrects them.

First, it said that the paper gives no estimate of the density of the runs of 589 other than that it is positive. The paper did give one, an explicit lower bound: the density is at least $10^{-1161089}$. This text now states that bound, and adds that it is tiny, so it shows that such runs keep occurring, not how often.

Second, version 1.0.2 said that the paper proves its result on fixed weights with no hypothesis beyond the model. The model itself assumes the Riemann hypothesis (RH), and the paper withdrew that wording in its version 1.3.2. This text now says that the result assumes only RH, which the model needs. The same sentence called such fixed weights a comb. The comb of the earlier paper is not of that kind, because its positions follow the phase of the first wave, and this text now says so.

Third, the status note of version 1.0.2, dated 27 November 2026, said that no complete human-readable proof had been published, although a written proof that claims to be complete, not refereed, was posted that day. The status note now follows the remark in the paper's version 1.3.2, dated 2 December 2026.

The other changes are updates, not corrections. They follow the later versions of the paper, up to 1.3.2, in which the upper bound was lowered from 593 to 592, so the open range is now 589 to 592, four values where there were five. A few terms are explained at first use, some sentences are plainer, the list of what the Lean check trusts is longer, the certified margin is given more exactly (at least $5.472\cdot10^{-5}$, where version 1.0.2 had about $5.5\cdot10^{-5}$), and December is added to the Use of AI line. The terms used here are explained in the sections below.
