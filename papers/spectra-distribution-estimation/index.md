---
layout: paper
title: "Spectra: Robust Estimation of Distribution Functions in Networks"
description: "Spectra estimates the cumulative distribution function (CDF) of a value held by network nodes, at every node, by running a vector version of Flow Updating averaging (one component per CDF point) while learning the min/max range; it converges under message loss and churn and adapts to value changes without restarts, unlike Adam2."
authors: ["Miguel Borges", "Paulo Jesus", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "Distributed Applications and Interoperable Systems (DAIS 2012)"
venue_type: conference
series: "LNCS 7272"
firstpage: 96
lastpage: 103
year: 2012
pub_date: "2012"
publisher: "Springer"
doi: "10.1007/978-3-642-30823-9_8"
pdf: /pdf/borges2012-spectra-dais-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready short paper, April 2012), with the Springer notice."
other_versions:
  - label: "Extended version: arXiv 1204.1373"
    url: "https://arxiv.org/abs/1204.1373"
keywords: ["distributed aggregation", "distribution function estimation", "cumulative distribution function", "CDF", "Flow Updating", "averaging", "fault tolerance", "message loss", "churn", "Adam2", "large-scale networks"]
abstract: |
  The distributed aggregation of simple aggregates such as minima/maxima, counts, sums and averages have been studied in the past and are important tools for distributed algorithms and network coordination. Nonetheless, this kind of aggregates may not be comprehensive enough to characterize biased data distributions or when in presence of outliers, making the case for richer estimates. This work presents Spectra, a distributed algorithm for the estimation of distribution functions over large scale networks. The estimate is available at all nodes and the technique depicts important properties: robustness when exposed to high levels of message loss, fast convergence speed and fine precision in the estimate. It can also dynamically cope with changes of the sampled local property and with churn, without requiring restarts. The proposed approach is experimentally evaluated and contrasted to a competing state of the art distribution aggregation technique.
bibtex: |
  @inproceedings{BorgesJBA12,
    author    = {Miguel Borges and Paulo Jesus and Carlos Baquero and Paulo S{\'{e}}rgio Almeida},
    title     = {Spectra: Robust Estimation of Distribution Functions in Networks},
    booktitle = {Distributed Applications and Interoperable Systems - 12th {IFIP} {WG} 6.1 International Conference, {DAIS} 2012},
    series    = {Lecture Notes in Computer Science},
    volume    = {7272},
    pages     = {96--103},
    publisher = {Springer},
    year      = {2012},
    doi       = {10.1007/978-3-642-30823-9_8}
  }
---

## Summary

Simple aggregates such as averages, sums or extremes do not describe skewed distributions or outliers well. A **distribution function** does. The previous state of the art for distributed CDF estimation, Adam2, is not fault tolerant and does not follow changing values. This short paper presents **Spectra**, which estimates the **cumulative distribution function (CDF)** of a value held at each node, with the estimate available at **every node**.

- **CDF points as averages.** The CDF is approximated by k pairs (s_j, e_j), where e_j is the fraction of nodes whose value is at most s_j. If each node contributes 1 when its value is at most s_j and 0 otherwise, the **average** of these contributions is e_j.
- **Vector Flow Updating.** Spectra runs [Flow Updating]({{ '/papers/fault-tolerant-aggregation-dynamic-networks/' | relative_url }}), the robust averaging algorithm (as in SRDS 2010), on **vectors**, with one component per CDF point. At the same time it computes the global **minimum and maximum** to place the interpolation points, adjusting the flows when that range changes.
- **Evaluation.** A round-based simulation measured with Kolmogorov–Smirnov distance.
  - Without faults, Spectra converges towards **zero error** and is orders of magnitude more precise than Adam2, which settles at a non-zero offset.
  - Under 5% to 20% **message loss**, Spectra still converges, while Adam2 shows a systematic error.
  - It adapts to **changes in input values** and to **churn** without restarting.

The full version is on arXiv (1204.1373).

## Cite this paper for

- **Spectra**: robust distributed estimation of **cumulative distribution functions**, available at every node.
- Reducing CDF estimation to **vector averaging** with Flow Updating, which gives tolerance to message loss and churn without restarts.

## Related papers (Carlos Baquero and co-authors)

- [Fast Distributed Estimation of Empirical Mass Functions over Anonymous Networks]({{ '/papers/fast-distributed-estimation-empirical-mass-functions/' | relative_url }}). IEEE CDC 2013, which compares average-consensus and max-consensus estimators of distributions.
- [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}). JPDC 2015.
- [Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/fault-tolerant-aggregation-dynamic-networks/' | relative_url }}). SRDS 2010.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE COMST 2015.
