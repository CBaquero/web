---
layout: paper
title: "A Survey of Distributed Data Aggregation Algorithms"
description: "A survey and taxonomy of distributed aggregation algorithms (count, sum, average and more), by communication structure and by computation principle, with practical selection guidelines."
authors: ["Paulo Jesus", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "IEEE Communications Surveys & Tutorials"
venue_type: journal
volume: 17
issue: 1
firstpage: 381
lastpage: 404
year: 2015
pub_date: "2015"
publisher: "IEEE"
doi: "10.1109/COMST.2014.2354398"
pdf: /pdf/jesus2015-survey-distributed-data-aggregation-comst-accepted.pdf
pdf_version: "Author's accepted manuscript (final revision, June 2014), with the IEEE copyright notice."
other_versions:
  - label: "Earlier version (2011): arXiv:1110.0725"
    url: "https://arxiv.org/abs/1110.0725"
keywords: ["distributed data aggregation", "survey", "taxonomy", "in-network aggregation", "decomposable aggregation functions", "duplicate-insensitive", "gossip", "averaging", "push-sum", "sketches", "Flajolet-Martin", "extrema propagation", "digests", "random walks", "network size estimation", "sensor networks", "peer-to-peer", "count", "sum", "average"]
abstract: |
  Distributed data aggregation is an important task, allowing the decentralized determination of meaningful global properties, which can then be used to direct the execution of other applications. The resulting values are derived by the distributed computation of functions like COUNT, SUM and AVERAGE. Some application examples deal with the determination of the network size, total storage capacity, average load, majorities and many others. In the last decade, many different approaches have been proposed, with different trade-offs in terms of accuracy, reliability, message and time complexity. Due to the considerable amount and variety of aggregation algorithms, it can be difficult and time consuming to determine which techniques will be more appropriate to use in specific settings, justifying the existence of a survey to aid in this task. This work reviews the state of the art on distributed data aggregation algorithms, providing three main contributions. First, it formally defines the concept of aggregation, characterizing the different types of aggregation functions. Second, it succinctly describes the main aggregation techniques, organizing them in a taxonomy. Finally, it provides some guidelines toward the selection and use of the most relevant techniques, summarizing their principal characteristics.
bibtex: |
  @article{JesusBA15,
    author    = {Paulo Jesus and Carlos Baquero and Paulo S{\'{e}}rgio Almeida},
    title     = {A Survey of Distributed Data Aggregation Algorithms},
    journal   = {IEEE Communications Surveys \& Tutorials},
    volume    = {17},
    number    = {1},
    pages     = {381--404},
    year      = {2015},
    doi       = {10.1109/COMST.2014.2354398}
  }
---

## Summary

Distributed systems often need **global properties computed by the nodes themselves**, such as network size, total storage, average load or majorities. Many algorithms for this kind of **distributed data aggregation** exist, with very different trade-offs in accuracy, fault tolerance, message and time complexity, and assumptions about the network. This survey organizes the field.

**What aggregation is.** The paper formalizes aggregation functions over multisets. It distinguishes **decomposable** (and self-decomposable) functions, which can be computed by merging partial results, from non-decomposable ones. It also separates **duplicate-sensitive** functions (count, sum, average) from **duplicate-insensitive** ones (min, max, distinct count). This yields a taxonomy of common functions, including median and mode, which explains why some functions are easy to compute in networks with multiple paths and others are not.

**Two taxonomies of algorithms.**

- By **communication** structure: hierarchy-based (trees and clusters), ring-based, flooding/broadcast, random walks, gossip-based, and hybrid approaches.
- By **computation** principle:
  - **hierarchical**: any decomposable function, computed over a tree;
  - **averaging**: push-sum style mass conservation, giving all functions derivable from the average;
  - **sketches**: hash-based such as Flajolet–Martin, or min-k / extrema-based, giving sums, counts and distinct counts;
  - **digests**: approximating the whole distribution, so any function, including quantiles;
  - **deterministic or randomized counting**.

**Practical guidelines.** Taxonomy tables classify the surveyed algorithms by the functions they support, and a summary table gives the advantages, disadvantages and requirements of each main class: accuracy, whether the result is available at one node or at all nodes, fault tolerance, support for network changes, message load, and the need for routing structures or identifiers. The paper then gives guidance for choosing a technique in specific settings.

## Cite this paper for

- A **survey of distributed data aggregation** algorithms (count, sum, average, network size estimation, distributions).
- The **taxonomy of aggregation functions**: decomposable versus non-decomposable, duplicate-sensitive versus duplicate-insensitive.
- **Taxonomies of aggregation algorithms** by communication pattern (tree, ring, flooding, random walk, gossip, hybrid) and by computation principle (hierarchical, averaging, sketches, digests, counting).
- **Guidelines for selecting** aggregation techniques according to accuracy, cost and fault-tolerance requirements.

## Related papers (Carlos Baquero and co-authors)

- [Spectra: Robust Estimation of Distribution Functions in Networks]({{ '/papers/spectra-distribution-estimation/' | relative_url }}). DAIS 2012, which estimates distribution functions with a vector version of Flow Updating.
- [Fault-Tolerant Aggregation by Flow Updating]({{ '/papers/fault-tolerant-aggregation-flow-updating/' | relative_url }}). DAIS 2009, the original Flow Updating paper.
- [Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes]({{ '/papers/extrema-propagation/' | relative_url }}). IEEE TPDS 2012.
- [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}). JPDC 2015.
- [Dependability in Aggregation by Averaging]({{ '/papers/dependability-aggregation-averaging/' | relative_url }}). INForum 2009 (arXiv 2010), on how message loss, crashes and interleaving break mass conservation in averaging-based aggregation.
- [Fault-Tolerant Aggregation: Flow-Updating Meets Mass-Distribution]({{ '/papers/flow-updating-meets-mass-distribution/' | relative_url }}). Distributed Computing 2017 (preliminary version at OPODIS 2011).
- [Spectra: Robust Estimation of Distribution Functions in Networks](https://arxiv.org/abs/1204.1373).
