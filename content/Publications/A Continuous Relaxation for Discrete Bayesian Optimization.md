---
title: "A Continuous Relaxation for Discrete Bayesian Optimization"
date: 2024-04-26
authors: "Richard Michael, Simon Bartels, Miguel González-Duque, Yevgen Zainchkovskyy, Jes Frellsen, Søren Hauberg, Wouter Boomsma"
venue: "arXiv preprint"
link: "https://arxiv.org/abs/2404.17452"
intro: "A way to run Bayesian optimization over discrete sequences by relaxing the objective to a continuous one, aimed at protein design settings where only a handful of measurements are affordable."
image: "/images/articles/a_continuous_relaxation.jpg"
---

To optimize efficiently over discrete data and with only few available target observations is a challenge in Bayesian optimization. We propose a continuous relaxation of the objective function and show that inference and optimization can be computationally tractable. We consider in particular the optimization domain where very few observations and strict budgets exist; motivated by optimizing protein sequences for expensive to evaluate bio-chemical properties. The advantages of our approach are two-fold: the problem is treated in the continuous setting, and available prior knowledge over sequences can be incorporated directly. More specifically, we utilize available and learned distributions over the problem domain for a weighting of the Hellinger distance which yields a covariance function. We show that the resulting acquisition function can be optimized with both continuous or discrete optimization algorithms and empirically assess our method on two bio-chemical sequence optimization tasks.
