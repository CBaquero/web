---
layout: paper
title: "Bitcoin's Power Law: Weak Structure, Strong Forecasts"
description: "Preprint (arXiv 2026) that tests the claim that Bitcoin's price follows a power law in time (P ~ t^β, β ≈ 5.7 over 2010–2026) with the Clauset–Shalizi–Newman (CSN) protocol and three time-domain adaptations. The distributional power law is rejected for UTXO balances and daily absolute returns, where a lognormal is preferred. The time-domain exponent varies by nearly a factor of three with the choice of time origin. Residual and scale-invariance diagnostics cannot tell a power law from a multi-component sigmoid stack. Across nine series, Bitcoin price is the only one that no single growth curve fits better than a power law, and a wave-stability bootstrap rejects a PL+AR(1) null at p = 0.015 (not Bonferroni-robust). Yet in walk-forward Diebold–Mariano tests against ten candidates, the in-sample winner (a three-sigmoid stack) forecasts poorly, while the plain power law beats every standard baseline at 12–24 month horizons. Weak structural evidence coexists with strong long-horizon forecasts."
authors: ["Carlos Baquero", "Raquel Menezes"]
venue: "arXiv:2605.21316 [stat.AP]"
venue_type: preprint
year: 2026
pub_date: "2026/05/20"
publisher: "arXiv"
report_number: "arXiv:2605.21316"
arxiv_id: "2605.21316"
doi: "10.48550/arXiv.2605.21316"
pdf: /pdf/baquero2026-bitcoin-power-law-weak-structure-strong-forecasts-arxiv.pdf
pdf_version: "Authors' preprint (arXiv v1, 20 May 2026)."
other_versions:
  - label: "arXiv abstract page: arXiv:2605.21316"
    url: "https://arxiv.org/abs/2605.21316"
keywords: ["Bitcoin", "power law", "Clauset-Shalizi-Newman", "CSN protocol", "lognormal", "UTXO", "time-series regression", "sigmoid", "adoption waves", "wave-stability bootstrap", "walk-forward validation", "Diebold-Mariano test", "forecasting", "cryptocurrency"]
abstract: |
  Bitcoin's price has been described as following a power law (PL) in time, P ~ t^β with β̂ ≈ 5.7 over 2010–2026. We test this claim using the Clauset–Shalizi–Newman protocol applied to Bitcoin's tail-relevant distributional series, and develop three principled time-domain adaptations of the protocol. We find that (i) the distributional power law is rejected on UTXO balances and daily |returns|, with lognormal preferred decisively; (ii) the fitted time-domain exponent varies by nearly a factor of three across reasonable shifts of the time origin — it is not specification-robust in the sense required for a shift-invariant structural reading; (iii) standard residual diagnostics and scale-invariance tests proposed in earlier work cannot distinguish a power law from a multi-component sigmoid stack fit to the same data; (iv) Bitcoin price stands apart in a cross-asset comparison spanning Bitcoin on-chain metrics and traditional asset classes: it is the only series in the nine-series in-sample test where no single-component growth curve improves on the power law, and the quarterly K=3 wave-stability bootstrap rejects the PL+AR(1) null on Bitcoin at p = 0.015 (strict 15% CV threshold) — a clear cross-asset separation, although not a Bonferroni-robust rejection; and (v) walk-forward Diebold–Mariano evaluation against ten candidates — including standard time-series baselines (RW with drift, auto-ARIMA, ETS, local-linear-trend) — shows the in-sample winner (multi-sigmoid) is among the worst long-horizon forecasters, while the simple power law dominates 12–24 month horizons against every standard baseline at p < 0.05, precisely because it does not commit to specific wave shapes. The fit–prediction tradeoff is the practical counterpart of the descriptive findings.
bibtex: |
  @misc{BaqueroM26btcpl,
    author        = {Carlos Baquero and Raquel Menezes},
    title         = {Bitcoin's Power Law: Weak Structure, Strong Forecasts},
    year          = {2026},
    eprint        = {2605.21316},
    archivePrefix = {arXiv},
    primaryClass  = {stat.AP},
    doi           = {10.48550/arXiv.2605.21316}
  }
---

## Summary

On log–log axes, Bitcoin's daily price against days since the genesis block (January 2009) lies close to a straight line from 2010 to 2026: a fitted exponent of about 5.6–5.7 with R² = 0.96. This has been read as a **power law** P ~ t^β, most recently with a mechanistic adoption and Metcalfe account (Santostasi and Perrenod, 2026), and it is widely used for long-horizon price projections. This paper applies the statistical scrutiny such a claim deserves.

- **Distributional tests (the standard CSN protocol).**
  - Applied to UTXO balances (yearly snapshots) and absolute daily returns (full sample and sub-periods), **8 of 11 tests reject the power law** at p < 0.05.
  - A **lognormal** is preferred whenever the tail is large enough to tell. The few failures to reject are artefacts of tail truncation.
- **Time-domain adaptations.** The CSN protocol does not apply directly to a price-versus-time regression, so the paper develops three analogues:
  - **A shift sweep**, analogous to CSN's choice of x_min: the fitted exponent varies by **nearly a factor of three** across reasonable choices of time origin, so it is not a robust structural constant.
  - **A bootstrap goodness-of-fit test on residual diagnostics:** standard residual and scale-invariance tests used in earlier work cannot distinguish a power law plus noise from a **multi-component sigmoid stack** (adoption waves).
  - **Vuong likelihood-ratio tests:** a three-sigmoid stack wins in-sample, even against flexibility controls with the same number of parameters (a degree-9 polynomial and a cubic B-spline).
- **Cross-asset comparison** (five Bitcoin on-chain metrics and traditional asset classes, nine series in all).
  - On-chain metrics look like single saturating adoption curves.
  - Bitcoin price is the **only series where no single-component growth curve beats the power law**.
  - A quarterly wave-stability bootstrap rejects a power law with AR(1) noise for Bitcoin at **p = 0.015**: a clear separation from the other assets, but not robust to Bonferroni correction.
- **Forecasting** (walk-forward Diebold–Mariano tests against ten candidates, including random walk with drift, auto-ARIMA, ETS and local linear trend).
  - The **in-sample winner, the multi-sigmoid, is among the worst long-horizon forecasters**.
  - The **plain power law beats every standard baseline at 12–24 month horizons** (p < 0.05), precisely because it does not commit to particular wave shapes.
- **Conclusion.** The power law is **weak as a structural law but strong as a long-horizon forecasting baseline**. This fit–prediction trade-off is the practical counterpart of the descriptive findings.
- **Limitations.** The wave-stability test is conservative, and its result depends on the AR(1) noise calibration. With 11 yearly cutoffs, the Diebold–Mariano tests have moderate power.

## Cite this paper for

- **A rigorous (CSN-based) test of the Bitcoin price power-law claim**, including the rejection of distributional power laws for UTXO balances and returns in favour of lognormals.
- **Time-domain adaptations of the Clauset–Shalizi–Newman protocol**: shift-sensitivity sweeps, bootstrap residual diagnostics and Vuong tests for trend regressions.
- **The fit–prediction trade-off**: a structurally weak power law still beats standard baselines at 12–24 month horizons, while better in-sample fits forecast worse.

## Related papers (Carlos Baquero and co-authors)

- [Bitcoin Price Prediction: Peer-Reviewed Evidence and Social Media Discourse]({{ '/papers/bitcoin-price-prediction-evidence-discourse/' | relative_url }}). arXiv 2026, a survey finding that no peer-reviewed model robustly beats the naive forecast at 1–6 months, with proposed evaluation standards.
- [Deceleration without Identification: Testing a Power-Law Trend in Bitcoin Prices under Persistent Noise]({{ '/papers/deceleration-without-identification-bitcoin/' | relative_url }}). arXiv 2026, with Raquel Menezes, a pre-registered low-frequency test showing deceleration in Bitcoin's trend without identifying whether it is a power law.
- [Bitcoin UTXO Values Are Heavy-Tailed but not Power-Law Distributed]({{ '/papers/bitcoin-utxo-heavy-tailed-not-power-law/' | relative_url }}). arXiv 2026, with Raquel Menezes, a pre-specified Clauset–Shalizi–Newman test that rejects a power law for UTXO values at eight snapshots from 2012 to 2025.
- [The Naive–Power Law Blend as a Robust Baseline for Bitcoin Price Forecasting]({{ '/papers/naive-power-law-blend-bitcoin-forecasting/' | relative_url }}). Digital Finance 2026, which builds on the finding that the power law forecasts well at long horizons and the naive forecast at short ones.
