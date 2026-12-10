---
layout: paper
title: "Fault-Tolerant Aggregation: Flow-Updating Meets Mass-Distribution"
description: "MDFU applies Flow-Updating's idempotent flow exchanges to classic mass-distribution averaging, giving the first convergence proof for a Flow-Updating-based algorithm (via Markov-chain mixing times, with bounded overhead under stochastic message loss), plus a linear-prediction variant (MDFU-LP) that removes the loss-induced bias in practice."
authors: ["Paulo Sérgio Almeida", "Carlos Baquero", "Martín Farach-Colton", "Paulo Jesus", "Miguel A. Mosteiro"]
venue: "Distributed Computing"
venue_type: journal
volume: 30
issue: 4
firstpage: 281
lastpage: 291
year: 2017
pub_date: "2016/11/09"
publisher: "Springer"
doi: "10.1007/s00446-016-0288-5"
pdf: /pdf/almeida2017-mdfu-dc-accepted.pdf
pdf_version: "Author's accepted manuscript (July 2016), with the Springer notice."
other_versions:
  - label: "Preliminary version: OPODIS 2011, LNCS 7109, pp. 513–527 (DOI 10.1007/978-3-642-25873-2_35)"
    url: "https://doi.org/10.1007/978-3-642-25873-2_35"
  - label: "arXiv:1109.4373 (OPODIS 2011 version)"
    url: "https://arxiv.org/abs/1109.4373"
keywords: ["distributed aggregation", "averaging", "Flow-Updating", "mass distribution", "gossip", "fault tolerance", "message loss", "convergence time", "Markov chains", "mixing time", "conductance", "sensor networks"]
abstract: |
  Flow-Updating (FU) is a fault-tolerant technique that has proved to be efficient in practice for the distributed computation of aggregate functions in communication networks where individual processors do not have access to global information. Previous distributed aggregation protocols, based on repeated sharing of input values (or mass) among processors, sometimes called Mass-Distribution (MD) protocols, are not resilient to communication failures (or message loss) because such failures yield a loss of mass. In this paper, we present a protocol which we call Mass-Distribution with Flow-Updating (MDFU). We obtain MDFU by applying FU techniques to classic MD. We analyze the convergence time of MDFU showing that stochastic message loss produces low overhead. This is the first convergence proof of an FU-based algorithm. We evaluate MDFU experimentally, comparing it with previous MD and FU protocols, and verifying the behavior predicted by the analysis. Finally, given that MDFU incurs a fixed deviation proportional to the message-loss rate, we adjust the accuracy of MDFU heuristically in a new protocol called MDFU with Linear Prediction (MDFU-LP). The evaluation shows that both MDFU and MDFU-LP behave very well in practice, even under high rates of message loss and even changing the input values dynamically.
bibtex: |
  @article{AlmeidaBFJM17,
    author    = {Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Mart{\'{\i}}n Farach-Colton and Paulo Jesus and Miguel A. Mosteiro},
    title     = {Fault-tolerant aggregation: Flow-Updating meets Mass-Distribution},
    journal   = {Distributed Computing},
    volume    = {30},
    number    = {4},
    pages     = {281--291},
    year      = {2017},
    doi       = {10.1007/s00446-016-0288-5}
  }
---

## Summary

Computing aggregates such as the average over a network, without global knowledge, is often done by **mass distribution** (MD): nodes repeatedly share parts of their values with neighbours, and the estimates converge to the average. A lost message, however, **loses mass**, so the result is wrong and the computation has to restart. [Flow-Updating]({{ '/papers/flow-updating/' | relative_url }}) (FU) avoids this with idempotent **flow** exchanges and works well in practice, but no convergence proof for an FU-based algorithm existed.

This paper combines the two in **MDFU** (Mass-Distribution with Flow-Updating) and analyses it.

- **Analysis without loss.** Using results on Markov-chain mixing times, MDFU converges in time 2 ln(*n*/ξ)/Φ(*G*)², where Φ(*G*) is the conductance of the graph and ξ the error guarantee.
- **Analysis under stochastic message loss.** With probability at least 1 − 1/*n*, and for a loss rate *f* below a bound that depends on the maximum degree Δ:
  - the multiplicative overhead on convergence time is bounded, and constant for small *f*;
  - after convergence, the expected estimate at any node lies within [(1 − ξ)(1 − *f*)*v*, (1 + ξ)*v*], where *v* is the true average.

  This is the **first convergence proof for an FU-based algorithm**.
- **Comparison with gossip.** With reliable links, MDFU's message complexity matches or beats gossip protocols. Gossip protocols that exchange with one random neighbour can be exponentially slower in the worst case, and can give arbitrarily bad results under link failures unless failures are detected.
- **MDFU-LP.** Under loss, MDFU converges with a bias proportional to the loss rate. The heuristic **MDFU with Linear Prediction** estimates missing flows instead of reusing the last one received.
- **Evaluation.**
  - MDFU performs comparably to FU and other algorithms on reliable networks, and shows the predicted bias under loss.
  - MDFU-LP converges to the correct value even at high loss rates, as fast as without loss.
  - Both tolerate dynamically changing inputs, unlike classic MD.

A preliminary version appeared at OPODIS 2011.

## Cite this paper for

- The **first convergence-time proof for a Flow-Updating-based** aggregation algorithm, including bounds under **stochastic message loss**.
- Making **mass-distribution averaging fault tolerant** with idempotent flows (MDFU).
- **MDFU-LP**, a linear-prediction heuristic that removes the loss-induced bias in practice.

## Related papers (Carlos Baquero and co-authors)

- [Fault-Tolerant Aggregation by Flow Updating]({{ '/papers/fault-tolerant-aggregation-flow-updating/' | relative_url }}). DAIS 2009, the original Flow Updating paper.
- [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}). JPDC 2015.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE Communications Surveys & Tutorials 2015.
- [Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes]({{ '/papers/extrema-propagation/' | relative_url }}). IEEE TPDS 2012.
