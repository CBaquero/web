---
layout: paper
title: "Distributed Generalized Linear Models: A Privacy-Preserving Approach"
description: "Fits linear regression from data streams or across distributed sites without sharing raw data. A modified QR-based least squares folds Qᵀy into an augmented R matrix, so each node shares only its small local R matrix, and combining these by another QR gives exactly the centralized solution. The method extends to generalized linear models (GLMs) by distributing each iteratively reweighted least squares step. On simulated data and real datasets (diamonds, CreditCard) the results match R's lm and glm to floating-point precision, a lightweight alternative to secure multiparty computation, homomorphic encryption or differential privacy."
authors: ["Daniel Tinoco", "Raquel Menezes", "Carlos Baquero"]
venue: "Computational Statistics"
venue_type: journal
volume: 40
issue: 9
firstpage: 5769
lastpage: 5790
year: 2025
pub_date: "2025/10/06"
publisher: "Springer"
doi: "10.1007/s00180-025-01673-8"
pdf: /pdf/tinoco2025-distributed-glm-compstat-accepted.pdf
pdf_version: "Authors' accepted manuscript (revised after review), with Springer's accepted-manuscript statement."
other_versions:
  - label: "Preprint on arXiv (2503.15287, March 2025), an earlier version"
    url: "https://arxiv.org/abs/2503.15287"
keywords: ["generalized linear models", "linear regression", "distributed statistical computing", "federated learning", "privacy-preserving machine learning", "QR decomposition", "iteratively reweighted least squares", "data streams", "incremental updates"]
abstract: |
  This paper presents a novel approach to classical linear regression, enabling accurate model computation from data streams or in a distributed setting while preserving data privacy in federated environments. We extend this framework to generalized linear models (GLMs), ensuring scalability and adaptability to diverse data distributions while maintaining privacy-preserving properties. To assess the effectiveness of our approach, we conduct numerical studies on both simulated and real datasets, comparing our method with conventional maximum likelihood estimation for GLMs using iteratively reweighted least squares. Our results demonstrate the advantages of the proposed method in distributed and federated settings.
bibtex: |
  @article{TinocoMB25,
    author    = {Daniel Tinoco and Raquel Menezes and Carlos Baquero},
    title     = {Distributed Generalized Linear Models: A Privacy-Preserving Approach},
    journal   = {Computational Statistics},
    volume    = {40},
    number    = {9},
    pages     = {5769--5790},
    year      = {2025},
    doi       = {10.1007/s00180-025-01673-8}
  }
---

## Summary

Fitting a regression model usually means pooling all the data in one place. That is often impossible when data is spread across sites, cannot be shared for privacy reasons, or keeps arriving as a stream. Building on classic work by Gentleman and by Chambers on updating least squares, the paper makes linear models and **GLMs** computable **incrementally, distributedly, and without sharing raw observations**.

- **QR-based least squares with an augmented R.** Ordinary least squares is solved through a **QR decomposition** of the design matrix augmented with the response, so Qᵀy is carried inside the R factor.
  - Q never needs to be stored, which saves memory.
  - **Streaming updates** fold new observations into R.
- **Distributed and privacy-preserving computation.** Each node computes the QR decomposition of its local data and shares only its small **local R matrix**. Stacking these and taking another QR gives the global R, and from it the **same coefficients as a centralized fit**.
  - Privacy covers each node's raw data, not the shared model.
  - The original observations cannot be recovered from a local R matrix alone.
  - Channels are assumed to be secured by standard cryptography.
- **System model.** The algorithms assume a permissive setting: all nodes communicate, channels are reliable and FIFO, and there are no crashes. Fault tolerance is left for later work.
- **Extension to GLMs.** Fitting a GLM by **iteratively reweighted least squares** becomes a sequence of distributed weighted least-squares solves, one per iteration, using the family's link and variance functions.
- **Evaluation.**
  - **Simulated data** (with 5 nodes, for example) and **real datasets**: diamond prices with a linear model, and **CreditCard** acceptance (1,319 applicants) with a binomial GLM and logit link.
  - Distributed and centralized coefficients agree within tight numerical tolerances, matching R's lm and glm up to floating-point precision.
- **Positioning.** The authors present the method as a computationally light alternative to **secure multiparty computation, homomorphic encryption and differential privacy** for this class of models.

## Cite this paper for

- **Exact distributed and federated linear regression** by sharing only local QR R factors, with results identical to a centralized fit and incremental streaming updates.
- **Distributed, privacy-preserving GLM fitting** by distributing each iteratively reweighted least squares step.
- **A lightweight alternative to cryptographic privacy techniques** (SMC, homomorphic encryption) for fitting regression models.

## Implementations

- [dbtnc/distributed_glm](https://github.com/dbtnc/distributed_glm) is the paper's implementation (Elixir, with R scripts), cited in the paper.

## Related papers (Carlos Baquero and co-authors)

- [Visual Spatial Learning: Single-Field Spatial Interpolation Using Convolutional Neural Networks]({{ '/papers/visual-spatial-learning-cnn-interpolation/' | relative_url }}). arXiv 2026, with Daniel Tinoco, Raquel Menezes and Alexandra Silva, on CNN interpolation of a single sparse spatial field as an alternative to Kriging.
- [The Naive–Power Law Blend as a Robust Baseline for Bitcoin Price Forecasting]({{ '/papers/naive-power-law-blend-bitcoin-forecasting/' | relative_url }}). Digital Finance 2026, another statistical-modelling paper with Daniel Tinoco.
- [Fast Distributed Estimation of Empirical Mass Functions over Anonymous Networks]({{ '/papers/fast-distributed-estimation-empirical-mass-functions/' | relative_url }}). IEEE CDC 2013, another distributed statistical estimation, here in anonymous networks.
