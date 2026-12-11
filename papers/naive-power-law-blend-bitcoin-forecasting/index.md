---
layout: paper
title: "The Naive–Power Law Blend as a Robust Baseline for Bitcoin Price Forecasting"
description: "Proposes NvPL, a minimal Bitcoin price forecast that blends today's price (short horizons) with a fitted power-law trend (long horizons) through a sigmoid in the horizon. Mean-reversion and momentum corrections, ridge, LASSO, elastic net, gradient boosting, random forests and 18 Bayesian structural time series models, some found by an autonomous AI agent (autoresearch), are tested on five non-overlapping two-year windows from 2016 to 2026. None reliably beats NvPL out of sample (Diebold–Mariano, Clark–West, Model Confidence Set). At 1–6 months persistence dominates, and aggressive in-sample tuning, including the agent's, reverses out of sample."
authors: ["Carlos Baquero", "Daniel Tinoco"]
venue: "Digital Finance"
venue_type: journal
volume: 8
issue: 4
year: 2026
pub_date: "2026/10/09"
publisher: "Springer"
doi: "10.1007/s42521-026-00226-y"
pdf: /pdf/baquero2026-nvpl-bitcoin-forecasting-digitalfinance-accepted-ccby.pdf
pdf_version: "Authors' accepted manuscript (final revision, September 2026), with Springer's accepted-manuscript statement. The same file is openly available on Zenodo under CC BY 4.0. In the journal it is article 60."
other_versions:
  - label: "Zenodo record of the manuscript, with earlier versions (April, June and July 2026), CC BY 4.0"
    url: "https://doi.org/10.5281/zenodo.22678659"
keywords: ["Bitcoin", "price prediction", "forecasting", "power law", "naive baseline", "random walk", "autoresearch", "AI agents", "overfitting", "Diebold–Mariano test", "Clark–West test", "Model Confidence Set", "Bayesian structural time series", "machine learning"]
abstract: |
  Bitcoin’s price follows a well-documented power law over long time scales, yet this trend alone is a poor short-term predictor: at horizons of a few months, today’s price outperforms any trend extrapolation. We construct a deliberately minimal baseline, the Naive–Power Law blend (NvPL), which interpolates smoothly from today’s price (at short horizons) to the fitted power-law trend (at long horizons), and ask whether more elaborate models can beat it out of sample. We compare a broad set of alternatives: mean-reversion and momentum corrections, shrinkage regressions (ridge, LASSO, and elastic net), tree-based machine learning (gradient boosting and random forests), and 18 Bayesian structural time series specifications, some hand-specified and some discovered by an autonomous AI agent (the autoresearch pattern). Every model is evaluated on five non-overlapping two-year periods spanning distinct market conditions (2016–2026). For every primary benchmark candidate—the blend and the shrinkage and tree learners—all tunable settings, including the baseline’s own, are selected on training data alone; the Bayesian specifications are deliberately granted more information as a diagnostic. None reliably improves on NvPL. Formal forecast-comparison tests (Diebold–Mariano, Clark–West, and the Model Confidence Set, with inference that treats the forecast origin as the observational unit) sharpen the picture for the primary candidates: no correction significantly improves on NvPL, and the confidence set retains NvPL while excluding the pure power law. The blend’s structure carries detectable predictive content over a pure no-change forecast (Clark–West), but strictly out of sample this content is too small to reliably separate the two in realized error at one to six months: persistence dominates, and the naive forecast is not excluded from the pooled confidence set. Return-based metrics agree, and no model demonstrates directional accuracy above the always-up rule once forecast dependence is accounted for. Aggressive in-sample tuning, including the agent’s, reverses sharply out of sample, illustrating how greedy search overfits non-stationary financial data. At one to six months, short-term Bitcoin prices are dominated by persistence, and NvPL is a stringent, reproducible benchmark that more complex models should be required to beat.
bibtex: |
  @article{BaqueroT26,
    author    = {Carlos Baquero and Daniel Tinoco},
    title     = {The Naive--Power Law Blend as a Robust Baseline for Bitcoin Price Forecasting},
    journal   = {Digital Finance},
    volume    = {8},
    number    = {4},
    pages     = {60},
    year      = {2026},
    doi       = {10.1007/s42521-026-00226-y}
  }
---

## Summary

Over long time scales Bitcoin's price follows a **power law in time**, but that trend is a poor short-term forecast: a few months ahead, **today's price** beats any trend extrapolation. The paper turns this into a deliberately minimal benchmark and asks whether anything more elaborate beats it out of sample.

- **The NvPL model.** The forecast for horizon Δt is a weighted mix of today's log-price and the power-law trend, p̂(t+Δt) = (1 − w)·pₜ + w·p_trend(t+Δt).
  - The weight w(Δt) is a sigmoid in the horizon, so short horizons use the naive forecast and long horizons use the trend.
  - The trend, 10^(a·log₁₀(d+s)+b), has two coefficients re-fitted by least squares at each forecast point, plus three structural parameters: the shift s, the sigmoid steepness and the crossover centre.
- **Challengers.**
  - Mean-reversion and momentum corrections.
  - Shrinkage regressions (ridge, LASSO, elastic net) and tree learners (gradient boosting, random forests).
  - **18 Bayesian structural time series (BSTS)** specifications, deliberately given more information as a diagnostic.
  - Some models were found by an **autonomous AI agent** (the *autoresearch* pattern: Claude Sonnet 4.6, a greedy keep-or-revert rule, 40 experiments).
- **Evaluation.**
  - Five **non-overlapping two-year holdout windows** (2016–2026) covering different market regimes.
  - For the primary candidates, all tunable settings, including the baseline's own, are chosen on training data only.
  - Formal tests: **Diebold–Mariano**, **Clark–West** and the **Model Confidence Set**, treating the forecast origin as the unit of inference. Return-based and directional metrics are also reported.
- **Findings.**
  - **Nothing reliably beats NvPL.** No correction improves on it significantly, and the confidence set keeps NvPL while excluding the pure power law.
  - **Persistence dominates at 1–6 months.** The blend has detectable predictive content over a no-change forecast (Clark–West), but too little to separate the two in realized error. No model beats the always-up rule in directional accuracy once forecast dependence is accounted for.
  - **Autoresearch overfits.** The agent found up to 50% in-sample improvement, but in-sample gains were negatively correlated with holdout performance. Training-only grid search that includes zero chooses zero correction in every window. Greedy search, sparse annual splits and a fixed baseline all contribute.
  - The negative result does not depend on the agent: the shrinkage, machine-learning and BSTS benchmarks reach it too.
- **Reproducibility.** All data, scripts and figures are archived, with a single `reproduce.sh` that regenerates the tables and tests.

## Cite this paper for

- **A simple, reproducible baseline for Bitcoin price forecasting** (NvPL) that more complex models should be required to beat.
- **Evidence that short-horizon (1–6 month) Bitcoin prices are dominated by persistence**, with formal forecast-comparison tests across five market regimes.
- **A cautionary case study of AI-agent "autoresearch" in finance**: greedy in-sample optimization on non-stationary data overfits and reverses out of sample.

## Implementations

- [Replication package on Zenodo](https://doi.org/10.5281/zenodo.22677944) (CC BY 4.0): the data, evaluation scripts and figure code cited in the paper, with a single `reproduce.sh` entry point.

## Related papers (Carlos Baquero and co-authors)

- [Bitcoin Price Prediction: Peer-Reviewed Evidence and Social Media Discourse]({{ '/papers/bitcoin-price-prediction-evidence-discourse/' | relative_url }}). arXiv 2026, a survey finding that no peer-reviewed model robustly beats the naive forecast at 1–6 months, with proposed evaluation standards.
- [Deceleration without Identification: Testing a Power-Law Trend in Bitcoin Prices under Persistent Noise]({{ '/papers/deceleration-without-identification-bitcoin/' | relative_url }}). arXiv 2026, with Raquel Menezes, a pre-registered low-frequency test showing deceleration in Bitcoin's trend without identifying whether it is a power law.
- [Bitcoin's Power Law: Weak Structure, Strong Forecasts]({{ '/papers/bitcoin-power-law-weak-structure-strong-forecasts/' | relative_url }}). arXiv 2026, with Raquel Menezes, which tests the power-law claim with the Clauset–Shalizi–Newman protocol and finds it weak as structure but strong as a 12–24 month forecaster.
- [Distributed Generalized Linear Models: A Privacy-Preserving Approach]({{ '/papers/distributed-generalized-linear-models/' | relative_url }}). Computational Statistics 2025, another statistical-modelling paper with Daniel Tinoco.
