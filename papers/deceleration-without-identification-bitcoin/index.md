---
layout: paper
title: "Deceleration without Identification: Testing a Power-Law Trend in Bitcoin Prices under Persistent Noise"
description: "Preprint (arXiv 2026) that asks how much fifteen years of Bitcoin prices can reveal about the shape of their long-run trend. When deviations from a trend are as persistent as a random walk, regressions on time find trends and high R² where none exist: simulated histories with constant drift and no power law reach a median R² of 0.90. The paper bounds the power of any low-frequency test, then applies a pre-registered, publicly hashed test of constant drift in expected log price against an added log-age term, using a few low-frequency averages (after Müller and Watson). The test is invariant to the noise scale and calibrated over a declared family of persistent deviations with a four-year cycle and declining volatility. Constant drift is rejected at nominal 5%, and a log-age coefficient of 5.7 is not rejected. But the rejection fails if persistence beyond a random walk is allowed, a Gompertz curve with a ceiling fits about as well, and whether deviations revert to the trend cannot be decided. Registered forecasts for 2027–2030 will be scored against future prices."
authors: ["Carlos Baquero", "Raquel Menezes"]
venue: "arXiv:2611.13962 [stat.AP]"
venue_type: preprint
year: 2026
pub_date: "2026/11/10"
publisher: "arXiv"
report_number: "arXiv:2611.13962"
arxiv_id: "2611.13962"
doi: "10.48550/arXiv.2611.13962"
pdf: /pdf/baquero2026-deceleration-without-identification-bitcoin-arxiv-ccby.pdf
pdf_version: "Authors' preprint (arXiv v1, 10 November 2026), licensed CC BY 4.0."
other_versions:
  - label: "arXiv abstract page: arXiv:2611.13962"
    url: "https://arxiv.org/abs/2611.13962"
keywords: ["Bitcoin", "power law", "trend identification", "persistent noise", "random walk", "spurious regression", "low-frequency econometrics", "Müller-Watson", "log-age trend", "Gompertz curve", "pre-registration", "prospective forecasts", "simulation calibration", "cryptocurrency"]
abstract: |
  Plotted against time since its first block on logarithmic axes, the price of Bitcoin lies close to a straight line, and a power law in time has been proposed as its long-run trend. A good fit is weak evidence: when deviations from a trend are as persistent as a random walk, regressions on time find trends and high R² where none exist. We first bound what fifteen years of weekly prices can reveal, then test only what is answerable. Using a few low-frequency averages, invariant to the noise scale and calibrated over a declared family of persistent deviations with a four-year cycle and declining volatility, we test constant drift in expected log price against an added log-age term. The procedure was fixed, validated and publicly hashed before it was applied once. Constant drift is rejected under this family at nominal 5%, and a log-age coefficient of 5.7, close to the published exponent, is not rejected. The rejection does not survive allowing persistence beyond a random walk, and a Gompertz curve with a ceiling fits about as well as the power law. Whether deviations revert to the trend cannot be decided. Registered forecasts for 2027-2030 will be scored by future prices.
bibtex: |
  @misc{BaqueroM26decel,
    author        = {Carlos Baquero and Raquel Menezes},
    title         = {Deceleration without identification: testing a power-law trend in {Bitcoin} prices under persistent noise},
    year          = {2026},
    eprint        = {2611.13962},
    archivePrefix = {arXiv},
    primaryClass  = {stat.AP},
    doi           = {10.48550/arXiv.2611.13962}
  }
---

## Summary

On log–log axes, Bitcoin's price against years since its genesis block lies near a straight line (R² = 0.956 for 2011–2026), and a power law in time has been proposed as its long-run trend. Trend shapes matter, because they describe the past about equally well but diverge sharply in their forecasts: the paper's central end-2030 forecasts range from about **85,000 to about 1,000,000 US dollars** across models. This paper asks **how much the record can actually tell us about the shape of the trend**.

- **Why a good fit is weak evidence.**
  - Deviations from the fitted power law are extremely persistent (Durbin–Watson about 0.005).
  - With random-walk-like deviations, regressions on time find trends and high R² **whether or not a trend exists** (spurious regression).
  - Simulated histories with Bitcoin's average growth and volatility, **constant drift and no power law** reach a median **R² of 0.90**, 14% fit better than Bitcoin, and their fitted exponents centre on 6.1.
- **First bound, then test.**
  - The paper declares a broad family of deviation models: persistence up to a random walk, a stochastic four-year cycle, and the volatility decline since 2011.
  - Within that family, it bounds the power of **any** test using the same low-frequency information. The trend question is answerable, but only just. Whether deviations **revert** to the trend is not: no test exceeds a power of about 0.2.
- **The test.** Does expected log price grow faster than a **constant drift**, in the direction of an added **log-age** term?
  - It uses a few **low-frequency averages** (Müller and Watson), is invariant to the unknown noise scale, and is calibrated by simulation over the whole family.
  - Data are weekly anchors of daily closes (Mt. Gox until 2012, then Bitstamp) from 2011 to September 2026.
  - The test, its critical value and its validation gates were **fixed, validated and publicly hashed before it was run once**. Because the authors had studied this record before, it is framed as a **pre-registered reanalysis**.
- **Results.**
  - Constant drift is **rejected at nominal 5%** within the declared family.
  - A log-age coefficient of **5.7**, close to the published power-law exponent, is **not rejected**.
- **But not identified.**
  - The rejection **does not survive** widening the family to persistence beyond a random walk (fractional d up to 1.4): smooth, long-lived swings can mimic a bending trend.
  - A **Gompertz curve with a ceiling** fits about as well as the power law.
  - So the data show **deceleration without identifying its form**.
- **Prospective test.** Forecasts for 2027–2030 were registered on OSF and will be scored against future prices.

## Cite this paper for

- **Spurious trends under persistent noise in Bitcoin prices**: why a high-R² log–log fit is weak evidence for a power-law trend.
- **A pre-registered, simulation-calibrated low-frequency test** of constant drift against a log-age (power-law) trend, with power bounds on what fifteen years of data can identify.
- **Evidence of deceleration in Bitcoin's growth without identification of its form**: power law and Gompertz fit about equally, and mean reversion cannot be decided.

## Implementations

- [Replication package](https://doi.org/10.5281/zenodo.23218896) on Zenodo (software, MIT license), for protocol btc-logage-drift-v1, as cited in the paper.
- [Pre-registration on OSF](https://osf.io/2rdty) (registered 7 October 2026), with the protocol and the prospective 2027–2030 forecasts.

## Related papers (Carlos Baquero and co-authors)

- [Bitcoin's Power Law: Weak Structure, Strong Forecasts]({{ '/papers/bitcoin-power-law-weak-structure-strong-forecasts/' | relative_url }}). arXiv 2026, with Raquel Menezes, which found the power law weak as structure but strong as a long-horizon forecaster; this paper asks what the trend can be identified as at all.
- [Bitcoin UTXO Values Are Heavy-Tailed but not Power-Law Distributed]({{ '/papers/bitcoin-utxo-heavy-tailed-not-power-law/' | relative_url }}). arXiv 2026, with Raquel Menezes, another pre-specified test of a Bitcoin power-law claim.
- [The Naive–Power Law Blend as a Robust Baseline for Bitcoin Price Forecasting]({{ '/papers/naive-power-law-blend-bitcoin-forecasting/' | relative_url }}). Digital Finance 2026, on using the power-law trend as a forecasting baseline.
