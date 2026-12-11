---
layout: paper
title: "Bitcoin Price Prediction: Peer-Reviewed Evidence and Social Media Discourse"
description: "Survey preprint (arXiv 2026) of Bitcoin price prediction research, sorted by evaluation methodology and contrasted with methodological debate on X/Twitter. Its central finding: at 1–6 month horizons, no peer-reviewed study shows robust superiority over the naive 'today's price' forecast across several market regimes. Daily predictability exists but does not extend to hourly or monthly horizons and may not survive transaction costs. The stock-to-flow model fails out of sample, Metcalfe's Law valuations have been challenged as spurious, and the price power law, though compelling, lacks formal distributional tests. Practitioners on social media raise valid critiques (OLS violations, backtest overfitting, spurious regression) that academia has not formalized. The paper proposes mandatory standards: walk-forward evaluation, multi-regime holdouts, naive baselines, zero in hyperparameter grids, and Diebold–Mariano tests. The field needs better evaluation, not more models."
authors: ["Carlos Baquero"]
venue: "arXiv:2606.00071 [q-fin.GN]"
venue_type: preprint
year: 2026
pub_date: "2026/05/20"
publisher: "arXiv"
report_number: "arXiv:2606.00071"
arxiv_id: "2606.00071"
doi: "10.48550/arXiv.2606.00071"
pdf: /pdf/baquero2026-bitcoin-price-prediction-survey-arxiv.pdf
pdf_version: "Author's preprint (arXiv v1, 20 May 2026)."
other_versions:
  - label: "arXiv abstract page: arXiv:2606.00071"
    url: "https://arxiv.org/abs/2606.00071"
keywords: ["Bitcoin", "price prediction", "forecasting", "survey", "naive baseline", "random walk", "walk-forward evaluation", "multi-regime holdout", "Diebold-Mariano test", "stock-to-flow", "Metcalfe's law", "power law", "backtest overfitting", "social media", "research methodology"]
abstract: |
  Bitcoin price prediction has attracted hundreds of academic papers and continuous social media debate, yet the field lacks consensus on even basic questions: can any model beat a naive "today's price" baseline at horizons of one to six months? We survey the peer-reviewed landscape, categorize papers by evaluation methodology, and contrast academic findings with informal but substantive discourse on X/Twitter. The picture that emerges is sobering. At short-to-medium horizons, no peer-reviewed study has shown robust superiority over the naive baseline across multiple market regimes. Daily predictability is real but does not extend to hourly or monthly horizons, and may not survive transaction costs. The stock-to-flow model has failed formal out-of-sample testing, and Metcalfe's Law valuations have been challenged as spurious. The Bitcoin price power law, while empirically compelling, has not been subjected to formal distributional tests. Meanwhile, social media practitioners raise valid statistical critiques — ordinary least squares (OLS) violations, backtest overfitting, spurious regressions — that the academic literature has not formalized. We identify open research directions and propose concrete methodological standards for future work — walk-forward evaluation, multi-regime holdout windows, naive baseline comparison, inclusion of zero in hyperparameter grids, and Diebold-Mariano significance testing — arguing that the field's primary need is not more models but better evaluation.
bibtex: |
  @misc{Baquero26btcpred,
    author        = {Carlos Baquero},
    title         = {Bitcoin Price Prediction: Peer-Reviewed Evidence and Social Media Discourse},
    year          = {2026},
    eprint        = {2606.00071},
    archivePrefix = {arXiv},
    primaryClass  = {q-fin.GN},
    doi           = {10.48550/arXiv.2606.00071}
  }
---

## Summary

Hundreds of papers predict Bitcoin's price, yet the field cannot answer a basic question: **can any model beat the naive "today's price" forecast at one to six months?** This survey sorts the peer-reviewed literature by **evaluation methodology**, contrasts it with methodological debate on **X/Twitter**, and proposes standards.

- **A taxonomy of tasks.** Price-level forecasting, return forecasting, direction classification, structural valuation and bubble or regime detection each have their own naive baseline and metrics, so results across tasks are not comparable.
- **The peer-reviewed landscape.** Most papers use single train/test splits, in-sample metrics or no naive baseline, so they cannot establish genuine predictive ability, and models tuned to one regime (a bull run) can fail in another (a crypto winter).
- **Established, and not.**
  - The **naive baseline** is competitive up to about 30 days and, at 1–6 months, **no peer-reviewed study beats it robustly across regimes**.
  - **Daily** predictability is real but frequency-specific, and statistical gains need not be economic gains after transaction costs.
  - **Stock-to-flow** fails out of sample: its significance vanishes with time fixed effects, because it is confounded with the log-time trend.
  - **Metcalfe's Law** valuations have been challenged as spurious.
  - The **power-law trend** is the clearest candidate at multi-year horizons, but had not been formally tested (Clauset et al.).
- **Social media as informal peer review** (illustrative, not systematic).
  - Practitioners rightly point out that OLS on log–log prices violates the Gauss–Markov assumptions (non-stationarity, autocorrelation, skew, fat tails).
  - They cite power-law testing standards and backtest-overfitting risks, and the paper notes that academia has not formalized these critiques.
  - Social media also hosts inflated claims, such as 95–99% "accuracy".
- **Open questions.**
  - Can any model beat naive at 1–6 months across regimes, given that only one multi-regime study exists so far and found none?
  - Do non-linear models or external data (macro indicators, sentiment, order flow) help under proper evaluation?
- **Proposed standards.**
  - **Mandatory:** (1) walk-forward or rolling evaluation; (2) at least three **multi-regime holdout** windows; (3) **naive baseline** comparison; (4) **zero in hyperparameter grids**, i.e. include the null; (5) **Diebold–Mariano** tests, with the Model Confidence Set for multiple models.
  - **Recommended:** economic-significance testing, explicit task and horizon, and published data splits.
- **Conclusion.** "The field's primary need is not more models but better evaluation."

## Cite this paper for

- **The state of evidence on Bitcoin price prediction**: no peer-reviewed model robustly beats the naive forecast at 1–6 months across market regimes.
- **Methodological standards for cryptocurrency forecasting research**: walk-forward evaluation, multi-regime holdouts, naive baselines, zero in hyperparameter grids and Diebold–Mariano testing.
- **The gap between academic Bitcoin-model research and practitioner critiques on social media** (OLS violations, backtest overfitting, spurious regression, untested power laws).

## Related papers (Carlos Baquero and co-authors)

- [The Naive–Power Law Blend as a Robust Baseline for Bitcoin Price Forecasting]({{ '/papers/naive-power-law-blend-bitcoin-forecasting/' | relative_url }}). Digital Finance 2026, with Daniel Tinoco, the multi-regime study this survey cites, in which no correction beats the naive forecast at monthly horizons.
- [Bitcoin's Power Law: Weak Structure, Strong Forecasts]({{ '/papers/bitcoin-power-law-weak-structure-strong-forecasts/' | relative_url }}). arXiv 2026, with Raquel Menezes, which carries out the formal Clauset–Shalizi–Newman tests of the power law that this survey calls for.
- [Deceleration without Identification: Testing a Power-Law Trend in Bitcoin Prices under Persistent Noise]({{ '/papers/deceleration-without-identification-bitcoin/' | relative_url }}). arXiv 2026, with Raquel Menezes, on spurious trends under persistent noise.
