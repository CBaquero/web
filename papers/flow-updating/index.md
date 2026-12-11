---
layout: paper
title: "Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks"
description: "A gossip-style averaging algorithm based on idempotent flow updates that tolerates message loss, node crashes and churn without restarts."
authors: ["Paulo Jesus", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "Journal of Parallel and Distributed Computing"
venue_type: journal
volume: 78
firstpage: 53
lastpage: 64
year: 2015
pub_date: "2015/04"
publisher: "Elsevier"
doi: "10.1016/j.jpdc.2015.02.003"
pdf: /pdf/jesus2015-flow-updating-jpdc-accepted.pdf
pdf_version: "Author's accepted manuscript (accepted 16 February 2015), made available under the CC BY-NC-ND 4.0 license."
other_versions:
  - label: "Earlier conference version: Fault-Tolerant Aggregation for Dynamic Networks, SRDS 2010"
    url: "/web/papers/fault-tolerant-aggregation-dynamic-networks/"
keywords: ["flow updating", "distributed aggregation", "averaging", "gossip-based aggregation", "fault tolerance", "message loss", "churn", "dynamic networks", "mass conservation", "push-sum", "idempotent messages", "failure detectors", "asynchronous networks", "network size estimation"]
abstract: |
  Data aggregation is a fundamental building block of modern distributed systems. Averaging based approaches, commonly designated gossip-based, are an important class of aggregation algorithms as they allow all nodes to produce a result, converge to any required accuracy, and work independently from the network topology. However, existing approaches exhibit many dependability issues when used in faulty and dynamic environments. This paper describes and evaluates a fault tolerant distributed aggregation technique, Flow Updating, which overcomes the problems in previous averaging approaches and is able to operate on faulty dynamic networks. Experimental results show that this novel approach outperforms previous averaging algorithms; it self-adapts to churn and input value changes without requiring any periodic restart, supporting node crashes and high levels of message loss, and works in asynchronous networks. Realistic concerns have been taken into account in evaluating Flow Updating, like the use of unreliable failure detectors and asynchrony, targeting its application to realistic environments.
bibtex: |
  @article{JesusBA15b,
    author    = {Paulo Jesus and Carlos Baquero and Paulo S{\'{e}}rgio Almeida},
    title     = {Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks},
    journal   = {Journal of Parallel and Distributed Computing},
    volume    = {78},
    pages     = {53--64},
    year      = {2015},
    doi       = {10.1016/j.jpdc.2015.02.003}
  }
---

## Summary

**Averaging-based (gossip) aggregation** lets every node compute global averages, and from them sums and counts such as network size, by repeatedly exchanging and averaging values with neighbours. Classic algorithms such as push-sum rely on **mass conservation**: the sum of all node values must stay constant. A single lost message, or a crashed node, destroys mass and makes the result converge to the wrong value. Most approaches therefore need reliable delivery, extra recovery mechanisms or periodic restarts, which handle churn and changing inputs poorly.

**Flow Updating** avoids this by not storing the estimate itself. Each node *i* keeps its input value *vᵢ* and, for each neighbour *j*, a **flow** *fᵢⱼ*, the net amount it has "sent" along that edge. Its estimate is always derived as *eᵢ = vᵢ − Σⱼ fᵢⱼ*. In each round, a node averages its own estimate with the estimates reported by its neighbours and adjusts its flows so that every neighbour would reach that average. It then sends each neighbour its flow along their shared edge, and the neighbour sets its own flow to the negated value, *fⱼᵢ = −fᵢⱼ*.

Messages carry flows, not increments, so they are **idempotent**: a newer message simply overwrites an older one, and a lost message only delays convergence. Mass conservation is not kept at every instant, but the system **converges** to it as the flows on each edge become skew-symmetric. A **failure detector** supplies the current neighbour set. Flows to departed or crashed nodes are dropped, and new neighbours start with zero flow, so the algorithm **self-adapts to churn and input changes without restarts**.

The evaluation compares Flow Updating with earlier averaging algorithms in synchronous and **asynchronous** settings, using realistic **unreliable failure detectors**, under **high message loss**, **node crashes** and **churn**, and with changing input values. Flow Updating outperforms the earlier algorithms while keeping its accuracy.

## Cite this paper for

- **Flow Updating**, fault-tolerant averaging-based distributed aggregation that uses **idempotent flow messages** instead of conserved mass.
- Averaging that **tolerates message loss and node crashes** and **self-adapts to churn and input changes** without periodic restarts.
- Distributed aggregation in **dynamic, asynchronous networks with unreliable failure detectors**.

## Related papers (Carlos Baquero and co-authors)

- [Aggregation Protocols in Light of Reliable Communication]({{ '/papers/aggregation-protocols-reliable-communication/' | relative_url }}). NCA 2017, an empirical comparison of Push-Sum, Flow Updating and DRG under loss, duplication and partitions, with and without an exactly-once layer.
- [Spectra: Robust Estimation of Distribution Functions in Networks]({{ '/papers/spectra-distribution-estimation/' | relative_url }}). DAIS 2012, which estimates distribution functions with a vector version of Flow Updating.
- [Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/fault-tolerant-aggregation-dynamic-networks/' | relative_url }}). SRDS 2010, the earlier conference version.
- [Fault-Tolerant Aggregation by Flow Updating]({{ '/papers/fault-tolerant-aggregation-flow-updating/' | relative_url }}). DAIS 2009, the original Flow Updating paper.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE COMST 2015.
- [Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes]({{ '/papers/extrema-propagation/' | relative_url }}). IEEE TPDS 2012.
- [Fault-Tolerant Aggregation: Flow-Updating Meets Mass-Distribution]({{ '/papers/flow-updating-meets-mass-distribution/' | relative_url }}). Distributed Computing 2017 (preliminary version at OPODIS 2011).
- [Dependability in Aggregation by Averaging]({{ '/papers/dependability-aggregation-averaging/' | relative_url }}). INForum 2009 (arXiv 2010), on how message loss, crashes and interleaving break mass conservation in averaging-based aggregation.
