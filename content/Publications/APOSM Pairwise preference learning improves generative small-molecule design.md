---
title: "APOSM: Pairwise preference learning improves generative small-molecule design"
date: 2026-06-10
authors: "Marcus W. Dreisler, Richard Michael, Nikos Hatzakis, Wouter Boomsma"
venue: "bioRxiv preprint"
link: "https://doi.org/10.64898/2026.06.06.730554"
intro: "Training the surrogate model on pairwise comparisons between molecules, rather than absolute scores, gives a more reliable signal for choosing which small molecules to make and test next."
---

Small-molecule lead refinement is constrained by the cost of synthesizing and assaying candidates, making the surrogate models that prioritize compounds for experimental testing central to the design process. The reliability of such surrogates is limited by the noise and sparsity of screening measurements. We show that training the surrogate on pairwise comparisons between candidate molecules, rather than on absolute predicted scores, yields a substantially more reliable signal for active candidate selection in this regime. We develop APOSM, an active-learning algorithm that combines a fragment-based generator, a pairwise message-passing graph neural network surrogate, and probabilistic ranking inside a batched acquisition loop. On the Practical Molecular Optimization benchmark and a GPCR ligand rediscovery task, APOSM improves target attainment and sampling efficiency over unguided fragment-based optimization, the Graph-GA genetic algorithm, and a pointwise-regression ablation, with the largest gains on tasks where absolute scores are hardest to calibrate.
