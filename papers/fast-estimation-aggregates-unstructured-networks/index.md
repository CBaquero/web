---
layout: paper
title: "Fast Estimation of Aggregates in Unstructured Networks"
description: "The conference paper that introduced Extrema Propagation: nodes propagate pointwise minimums of random vectors, using duplicate-insensitive messages, and a maximum-likelihood estimator from extreme value theory turns them into an estimate of a sum of positive reals (e.g., network size) at every node, in a number of steps equal to the diameter, tolerating message loss."
authors: ["Carlos Baquero", "Paulo Sérgio Almeida", "Raquel Menezes"]
venue: "2009 Fifth International Conference on Autonomic and Autonomous Systems (ICAS)"
venue_type: conference
firstpage: 88
lastpage: 93
year: 2009
pub_date: "2009"
publisher: "IEEE"
doi: "10.1109/ICAS.2009.31"
pdf: /pdf/baquero2009-fast-estimation-aggregates-icas-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, January 2009), with the IEEE notice. Its text is identical to the published version."
other_versions:
  - label: "Extended journal version: Extrema Propagation, IEEE TPDS 2012"
    url: "/web/papers/extrema-propagation/"
keywords: ["Extrema Propagation", "distributed aggregation", "network size estimation", "sum estimation", "duplicate-insensitive", "extreme value theory", "maximum likelihood estimator", "unstructured networks", "peer-to-peer", "sensor networks", "message loss"]
abstract: |
  Aggregation of data values plays an important role on distributed computations, in particular over peer-to-peer and sensor networks, as it can provide a summary of some global system property and direct the actions of self-adaptive distributed algorithms. Examples include using estimates of the network size to dimension distributed hash tables or estimates of the average system load to direct load-balancing. Distributed aggregation using non-idempotent functions, like sums, is not trivial as it is not easy to prevent a given value from being accounted for multiple times; this is especially the case if no centralized algorithms or global identifiers can be used. This paper introduces Extrema Propagation, a probabilistic technique for distributed estimation of the sum of positive real numbers. The technique relies on the exchange of duplicate insensitive messages and can be applied in flood and/or epidemic settings, where multi-path routing occurs; it is tolerant of message loss; it is fast, as the number of message exchange steps equals the diameter; and it is fully distributed, with no single point of failure and the result produced at every node.
bibtex: |
  @inproceedings{BaqueroAM09,
    author    = {Carlos Baquero and Paulo S{\'{e}}rgio Almeida and Raquel Menezes},
    title     = {Fast Estimation of Aggregates in Unstructured Networks},
    booktitle = {Fifth International Conference on Autonomic and Autonomous Systems, {ICAS} 2009},
    pages     = {88--93},
    publisher = {{IEEE} Computer Society},
    year      = {2009},
    doi       = {10.1109/ICAS.2009.31}
  }
---

## Summary

Summing values across a network, for example to count nodes, is hard without a tree or global identifiers. Over multi-path routing, a value can be counted more than once. Only idempotent functions such as **min** and **max** are naturally **duplicate-insensitive**. This paper introduces **Extrema Propagation**, which reduces the estimation of a sum of positive reals to propagating minimums.

- **Technique.** The paper presents it for counting nodes, the case it concentrates on. Each node generates a vector of K random values, for example from the exponential distribution Exp(1). Nodes repeatedly exchange vectors with their neighbours and keep the **pointwise minimum**. Messages are duplicate-insensitive, so the technique works with flooding or epidemic dissemination.
- **Estimator.** **Extreme value theory** gives a **maximum-likelihood estimator** of the sum, N̂ = K / Σ −log(1 − F(x[i])), from the K minimums. For the exponential distribution this becomes N̂ = K / Σ x[i], and the paper derives an **unbiased** variant with tighter error bounds. Precision depends only on K, not on network size.
- **Speed.** Every node has the estimate after a number of steps equal to the **network diameter**, the theoretical minimum. A tree-based approach needs at least 3D/2 steps to make the result available everywhere.
- **Compact messages.** Storing only a 5-bit exponent per value is enough. A 10% error with 95% confidence needs about 240 bytes per message.
- **Fault tolerance.** Each message supersedes the previous ones, so **message loss** and slow links only delay convergence. With small changes to the round structure, the algorithm avoids deadlock. There is no single point of failure, and the result is available at every node.

The extended journal version, with encoding, termination and an experimental evaluation, is [Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes]({{ '/papers/extrema-propagation/' | relative_url }}) (IEEE TPDS 2012).

## Cite this paper for

- The **original presentation of Extrema Propagation** (2009): distributed estimation of sums and network size by propagating minimums of random vectors.
- **Duplicate-insensitive aggregation** of non-idempotent functions (sums, counts) using **extreme value theory** and maximum-likelihood estimation.
- Estimating aggregates at **every node** in a number of steps equal to the network diameter, the theoretical minimum.

## Related papers (Carlos Baquero and co-authors)

- [Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes]({{ '/papers/extrema-propagation/' | relative_url }}). IEEE TPDS 2012, the extended journal version.
- [Probabilistic Estimation of Network Size and Diameter]({{ '/papers/probabilistic-estimation-network-size-diameter/' | relative_url }}). LADC 2009.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE COMST 2015.
