---
layout: paper
title: "Fast Distributed Estimation of Empirical Mass Functions over Anonymous Networks"
description: "Compares two ways for anonymous network agents to estimate the empirical probability mass function of their states: average consensus (1 scalar per message, exact but asymptotic) versus a probabilistic max-consensus estimator (M scalars per message, finite-time but approximate), characterizing when each is preferable."
authors: ["Håkan Terelius", "Damiano Varagnolo", "Carlos Baquero", "Karl Henrik Johansson"]
venue: "52nd IEEE Conference on Decision and Control (CDC)"
venue_type: conference
firstpage: 6771
lastpage: 6777
year: 2013
pub_date: "2013/12"
publisher: "IEEE"
doi: "10.1109/CDC.2013.6760962"
open_copy_url: "https://damianov.folk.ntnu.no/Publications/Terelius%20et%20al.%20-%202013%20-%20Fast%20Distributed%20Estimation%20of%20Probability%20Mass%20Functions%20over%20Anonymous%20Networks.pdf"
open_copy_label: "Submitted version (March 2013, then titled \"Fast Distributed Estimation of Probability Mass Functions over Anonymous Networks\"), on co-author Damiano Varagnolo's homepage. It differs from the published paper."
keywords: ["distributed estimation", "empirical distribution", "probability mass function", "anonymous networks", "average consensus", "max consensus", "order statistics", "data aggregation", "privacy", "wireless sensor networks"]
abstract: |
  The aggregation and estimation of values over networks is fundamental for distributed applications, such as wireless sensor networks. Estimating the average, minimal and maximal values has already been extensively studied in the literature. In this paper, we focus on estimating empirical distributions of values in a network with anonymous agents. In particular, we compare two different estimation strategies in terms of their convergence speed, accuracy and communication costs. The first strategy is deterministic and based on the average consensus protocol, while the second strategy is probabilistic and based on the max consensus protocol.
bibtex: |
  @inproceedings{TereliusVBJ13,
    author    = {H{\aa}kan Terelius and Damiano Varagnolo and Carlos Baquero and Karl Henrik Johansson},
    title     = {Fast distributed estimation of empirical mass functions over anonymous networks},
    booktitle = {Proceedings of the 52nd {IEEE} Conference on Decision and Control, {CDC} 2013},
    pages     = {6771--6777},
    publisher = {{IEEE}},
    year      = {2013},
    doi       = {10.1109/CDC.2013.6760962}
  }
---

## Summary

Averages, minimums and maximums discard most of the information in a set of values. This paper studies how **anonymous** agents in a network can estimate the **empirical probability mass function (PMF)** of their states: the fraction of agents in each state. The goals are no leaders, privacy (no single agent can be traced), constant message size, and **speed**.

It compares two estimators.

- **Average consensus.** Deterministic, as in [Spectra]({{ '/papers/spectra-distribution-estimation/' | relative_url }}) and related CDF estimators. For each state, agents average an indicator of being in that state. Each message carries 1 scalar per state, and the estimate converges to the **exact** PMF, but only **asymptotically**.
- **Max consensus.** Probabilistic, and the paper's proposed strategy. Agents generate random values and propagate **maximums**, in the spirit of [Extrema Propagation]({{ '/papers/extrema-propagation/' | relative_url }}). This converges in **finite time**, within the network diameter, which is about as fast as aggregation can be. The result is a statistical estimate whose precision depends on M, the number of scalars exchanged.
- **Analysis and comparison.**
  - The paper characterizes the max-consensus estimator using order statistics.
  - It compares the two estimators over time on line, cyclic, cyclic grid and geometric random networks of 100 agents.
- **Findings.**
  - Neither estimator is uniformly better.
  - When states are **geographically clustered**, so that nearby agents have similar states, max consensus is generally preferable, because it spreads information about the existence of other states faster.

## Cite this paper for

- **Distributed estimation of empirical distributions (PMFs)** in anonymous networks.
- A comparison of **average-consensus versus max-consensus** estimators: exact but asymptotic versus fast, finite-time but statistical, and when each is preferable.

## Related papers (Carlos Baquero and co-authors)

- [Spectra: Robust Estimation of Distribution Functions in Networks]({{ '/papers/spectra-distribution-estimation/' | relative_url }}). DAIS 2012.
- [Probabilistic Estimation of Network Size and Diameter]({{ '/papers/probabilistic-estimation-network-size-diameter/' | relative_url }}). LADC 2009.
- [Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes]({{ '/papers/extrema-propagation/' | relative_url }}). IEEE TPDS 2012.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE COMST 2015.
