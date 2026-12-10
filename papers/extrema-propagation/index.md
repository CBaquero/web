---
layout: paper
title: "Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes"
description: "A fast, fully distributed, duplicate-insensitive technique for estimating sums of positive reals, and network size, by propagating minima of random exponential values."
authors: ["Carlos Baquero", "Paulo Sérgio Almeida", "Raquel Menezes", "Paulo Jesus"]
venue: "IEEE Transactions on Parallel and Distributed Systems"
venue_type: journal
volume: 23
issue: 4
firstpage: 668
lastpage: 675
year: 2012
pub_date: "2012/04"
publisher: "IEEE"
doi: "10.1109/TPDS.2011.209"
pdf: /pdf/baquero2012-extrema-propagation-tpds-accepted.pdf
pdf_version: "Author's accepted manuscript (final revision, April 2011), with the IEEE copyright notice."
other_versions:
  - label: "Supplemental material (author's accepted version): encoding quality, termination and experimental evaluation"
    url: "https://cbaquero.github.io/web/pdf/baquero2012-extrema-propagation-tpds-supplement-accepted.pdf"
keywords: ["extrema propagation", "distributed aggregation", "network size estimation", "distributed sums", "probabilistic estimation", "extreme value theory", "duplicate-insensitive aggregation", "order statistics", "exponential distribution", "maximum likelihood estimator", "gossip", "epidemic protocols", "sensor networks", "peer-to-peer", "self-configuration"]
abstract: |
  Aggregation of data values plays an important role on distributed computations, in particular over peer-to-peer and sensor networks, as it can provide a summary of some global system property and direct the actions of self-adaptive distributed algorithms. Examples include using estimates of the network size to dimension distributed hash tables or estimates of the average system load to direct load-balancing. Distributed aggregation using non-idempotent functions, like sums, is not trivial as it is not easy to prevent a given value from being accounted for multiple times; this is especially the case if no centralized algorithms or global identifiers can be used. This paper introduces Extrema Propagation, a probabilistic technique for distributed estimation of the sum of positive real numbers. The technique relies on the exchange of duplicate insensitive messages and can be applied in flood and/or epidemic settings, where multi-path routing occurs; it is tolerant of message loss; it is fast, as the number of message exchange steps can be made just slightly above the theoretical minimum; and it is fully distributed, with no single point of failure and the result produced at every node.
bibtex: |
  @article{BaqueroAMJ12,
    author    = {Carlos Baquero and Paulo S{\'{e}}rgio Almeida and Raquel Menezes and Paulo Jesus},
    title     = {Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes},
    journal   = {IEEE Transactions on Parallel and Distributed Systems},
    volume    = {23},
    number    = {4},
    pages     = {668--675},
    year      = {2012},
    doi       = {10.1109/TPDS.2011.209}
  }
---

## Summary

Many self-adaptive distributed algorithms need a global quantity, such as how many nodes there are, the total load or an average, computed by the nodes themselves without a coordinator. Sums are hard to aggregate in networks with multiple paths, because a value that arrives by two routes gets counted twice. Building a spanning tree avoids duplicates but takes at least twice the network diameter and breaks easily. Collecting unique ids needs global identifiers and messages that grow with the network.

**Extrema Propagation** makes the aggregation **duplicate-insensitive** by relying only on the **minimum** function, which is idempotent. Each node draws a vector of *K* random numbers from an exponential distribution. For network size, every node uses rate 1. For a sum, a node holding the positive value *v* uses rate *v*. Nodes repeatedly exchange vectors with their neighbours and keep the **pointwise minimum**. Since the minimum of independent exponentials with rates *λᵢ* is exponential with rate *Σλᵢ*, the converged vector of minima is a sample from which every node can estimate the sum, or the number of nodes *N*.

The paper derives an **unbiased estimator**, *(K − 1) / Σ x[i]*, with relative standard deviation 1/√(K − 2). The precision depends only on *K*, not on network size. For example, *K* = 387 gives at most 10% error with 95% confidence.

Main properties:

- **Fast**: every node holds the exact pointwise minima after a number of rounds equal to the network diameter, the theoretical minimum. A termination-detection rule makes the estimate available a few rounds later.
- **Compact**: a coarse floating-point encoding with only **5 bits per value** keeps accuracy, so a 10%/95% estimate fits in about 240 bytes per message.
- **Robust**: it works over flooding or gossip with multi-path routing, tolerates message loss and asynchrony, and has no single point of failure. A node sends the same message to all neighbours, which suits broadcast media such as sensor networks.
- **General**: estimating sums of positive reals also gives counts, sums of naturals and averages.

The supplemental material evaluates encoding quality, termination and asynchronous runs with variable latency and up to 20% message loss. It compares the technique with averaging-based and sketch-based alternatives.

## Cite this paper for

- **Extrema Propagation** and **distributed network size estimation** without global identifiers or spanning trees.
- **Duplicate-insensitive distributed estimation of sums of positive real numbers** using minima of exponential random variables (extreme-value / order statistics).
- An **unbiased estimator** for sums and counts from *K* propagated minima, with accuracy independent of network size.
- **Fast aggregation in diameter rounds** over multi-path (flooding or gossip) networks, with compact encodings and termination detection.

## Related papers (Carlos Baquero and co-authors)

- [Fast Distributed Estimation of Empirical Mass Functions over Anonymous Networks]({{ '/papers/fast-distributed-estimation-empirical-mass-functions/' | relative_url }}). IEEE CDC 2013, which compares average-consensus and max-consensus estimators of distributions.
- [Fast Estimation of Aggregates in Unstructured Networks]({{ '/papers/fast-estimation-aggregates-unstructured-networks/' | relative_url }}). ICAS 2009, the original conference paper introducing Extrema Propagation.
- [Probabilistic Estimation of Network Size and Diameter]({{ '/papers/probabilistic-estimation-network-size-diameter/' | relative_url }}). LADC 2009, which runs Extrema Propagation with asynchronous rounds and extends it to diameter estimation.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE Communications Surveys and Tutorials, 2015.
- [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}). JPDC, 2015.
- [Spectra: Robust Estimation of Distribution Functions in Networks](https://arxiv.org/abs/1204.1373).
- [Fast Distributed Computation of Distances in Networks](https://arxiv.org/abs/1111.6087). IEEE CDC 2012.
