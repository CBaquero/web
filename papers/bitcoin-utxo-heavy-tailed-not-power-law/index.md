---
layout: paper
title: "Bitcoin UTXO Values Are Heavy-Tailed but not Power-Law Distributed: A Clauset-Shalizi-Newman Test across Eight Snapshots"
description: "Preprint (arXiv 2026) that formally tests whether the upper tail of Bitcoin's unspent transaction output (UTXO) values follows a power law. The exact UTXO set is reconstructed at eight block heights from 2012 to 2025 and validated against a Bitcoin Core snapshot. The Clauset–Shalizi–Newman protocol is adapted for exact discrete values, several near-tied cutoffs re-selected in every bootstrap replicate, and resampling by transaction; the protocol was fixed before inference, with dated amendments. A pure power law is rejected at every height, with Kolmogorov–Smirnov distances 5 to 40 times those under the fitted law. Exponents below 2 would predict single outputs larger than the whole coin supply. The local exponent rises from about 1.5 above 0.1 BTC to about 2.2 above 100 BTC. A lognormal, a stretched exponential and a power law with an exponential cutoff near 1,000 BTC fit better and predict held-out transactions better. The tail is heavy, curved and slowly drifting, but not a power law. Data and code are on Zenodo."
authors: ["Carlos Baquero", "Raquel Menezes"]
venue: "arXiv:2609.35395 [stat.AP]"
venue_type: preprint
year: 2026
pub_date: "2026/09/28"
publisher: "arXiv"
report_number: "arXiv:2609.35395"
arxiv_id: "2609.35395"
doi: "10.48550/arXiv.2609.35395"
pdf: /pdf/baquero2026-bitcoin-utxo-heavy-tailed-not-power-law-arxiv-ccby.pdf
pdf_version: "Authors' preprint (arXiv v1, 28 September 2026), licensed CC BY 4.0."
other_versions:
  - label: "arXiv abstract page: arXiv:2609.35395"
    url: "https://arxiv.org/abs/2609.35395"
keywords: ["Bitcoin", "UTXO", "unspent transaction outputs", "power law", "heavy tails", "Clauset-Shalizi-Newman", "lognormal", "stretched exponential", "truncated power law", "discrete distributions", "cluster bootstrap", "Kolmogorov-Smirnov", "blockchain data", "pre-registered analysis"]
abstract: |
  Power laws are often claimed for Bitcoin quantities from the slope of a log-log plot. We test one such claim with a formal protocol: whether the upper tail of the values of live unspent transaction outputs (UTXOs) follows a power law. We reconstruct the exact UTXO set at eight block heights from 2012 to 2025, validate it against an independent Bitcoin Core snapshot, and apply the Clauset-Shalizi-Newman protocol with three adaptations the data require: exact discrete support, several near-tied cutoffs retained and reselected in every bootstrap replicate, and resampling by transaction, because the outputs of one transaction are not independent. The protocol was fixed before inference and every later change is recorded. The pure power law is rejected at every height, with observed Kolmogorov-Smirnov distances five to forty times those the fitted law produces, and where the exponent is below 2 its extrapolation predicts, in expectation, several outputs each larger than the total coin supply. A lognormal, a stretched exponential and a power law with an exponential cutoff near a thousand bitcoin fit better in sample at every height, as families that contain the power law must, by margins that exceed those seen on simulated power-law tails at six of the eight heights, and they predict held-out transactions better at nearly every height. They rank differently from height to height, and the lognormal and the cutoff power law differ clearly at only two. The tail's shape and the share of supply it holds drifted slowly while the number of outputs grew seventy-fold. The rejection survives a null that reproduces the dependence measured within transactions, which halves the one exceptional effect size in the panel and changes no verdict. Bitcoin UTXO values are heavy-tailed but not power-law distributed.
bibtex: |
  @misc{BaqueroM26utxo,
    author        = {Carlos Baquero and Raquel Menezes},
    title         = {Bitcoin {UTXO} Values Are Heavy-Tailed but not Power-Law Distributed: A {Clauset-Shalizi-Newman} Test across Eight Snapshots},
    year          = {2026},
    eprint        = {2609.35395},
    archivePrefix = {arXiv},
    primaryClass  = {stat.AP},
    doi           = {10.48550/arXiv.2609.35395}
  }
---

## Summary

Power laws are often claimed for Bitcoin quantities on the strength of a straight line on a log–log plot. The prior literature on Bitcoin's ledger agrees that its distributions are heavy-tailed but disagrees about their form. This paper takes one such claim, that the **upper tail of live UTXO values** follows a power law, and tests it formally.

- **Data.** Bitcoin keeps no balances; its ledger is the set of **unspent transaction outputs**, each holding an integer number of satoshis.
  - The exact UTXO set is reconstructed by replaying the chain at **eight block heights** (200,000 to 900,000, from 2012 to 2025).
  - The reconstruction is validated against an independent **Bitcoin Core** snapshot.
- **Protocol.** The **Clauset–Shalizi–Newman (CSN)** protocol, with three adaptations the data require:
  1. exact **discrete** support;
  2. several **near-tied cutoffs** kept and re-selected in every bootstrap replicate;
  3. **resampling by transaction**, because the outputs of one transaction are not independent draws.

  The protocol was **fixed before inference**, and every later change is recorded as a dated amendment.
- **Results.**
  - **A pure power law is rejected at every height**: observed Kolmogorov–Smirnov distances are **5 to 40 times** those the fitted law itself produces.
  - At the seven heights where the fitted exponent is below 2, extrapolation predicts **several outputs each larger than the whole coin supply**.
  - The tail is heavy but **curved**: the local exponent rises from about **1.5 above 0.1 BTC** to about **2.2 above 100 BTC**.
  - A **lognormal**, a **stretched exponential** and a **power law with an exponential cutoff near 1,000 BTC** all fit better in-sample, beyond what simulated power-law tails show at six of the eight heights. They also **predict held-out transactions better** at nearly every height.
  - Their ranking changes from height to height, and the lognormal and the cutoff power law differ clearly at only two heights.
- **Robustness.** The rejection survives a null that reproduces the dependence measured within transactions. This halves the one exceptional effect size and changes no verdict.
- **Dynamics.** The tail's shape, and the share of supply it holds, drifted only slowly while the number of outputs grew **seventy-fold**: a more specific target for generative models than "a power law".

## Cite this paper for

- **Evidence that Bitcoin UTXO values are heavy-tailed but not power-law distributed**, at eight snapshots from 2012 to 2025, with lognormal and cutoff power-law alternatives.
- **Adapting the Clauset–Shalizi–Newman protocol to dependent, discrete blockchain data**: exact discrete support, retained near-tied cutoffs and a transaction-cluster bootstrap.
- **A pre-specified, amendment-logged analysis protocol** with full public data and code, as a model for testing power-law claims.

## Implementations

- [Data, analysis outputs and code](https://doi.org/10.5281/zenodo.22922174) on Zenodo (dataset, v1.1.0, CC BY 4.0). It includes the exact UTXO value vectors at nine block heights, the transaction-cluster samples, replay logs and validation gates, the analysis outputs and a bundle of the analysis repository.

## Related papers (Carlos Baquero and co-authors)

- [Deceleration without Identification: Testing a Power-Law Trend in Bitcoin Prices under Persistent Noise]({{ '/papers/deceleration-without-identification-bitcoin/' | relative_url }}). arXiv 2026, with Raquel Menezes, a pre-registered low-frequency test showing deceleration in Bitcoin's trend without identifying whether it is a power law.
- [Bitcoin's Power Law: Weak Structure, Strong Forecasts]({{ '/papers/bitcoin-power-law-weak-structure-strong-forecasts/' | relative_url }}). arXiv 2026, with Raquel Menezes, whose CSN tests already rejected a power law for UTXO balances and returns; this paper is the full, pre-specified test on UTXO values.
- [The Naive–Power Law Blend as a Robust Baseline for Bitcoin Price Forecasting]({{ '/papers/naive-power-law-blend-bitcoin-forecasting/' | relative_url }}). Digital Finance 2026, on the power law in Bitcoin's price over time.
