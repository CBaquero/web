---
layout: paper
title: "Fault-Tolerant Aggregation by Flow Updating"
description: "The original Flow Updating paper: a distributed averaging aggregation algorithm that keeps inputs fixed and exchanges idempotent flow updates instead of 'mass', so it tolerates heavy message loss that breaks push-sum and DRG, and converges faster with fewer messages."
authors: ["Paulo Jesus", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "Distributed Applications and Interoperable Systems (DAIS 2009)"
venue_type: conference
series: "LNCS 5523"
firstpage: 73
lastpage: 86
year: 2009
pub_date: "2009"
publisher: "Springer"
doi: "10.1007/978-3-642-02164-0_6"
pdf: /pdf/jesus2009-flow-updating-dais-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, March 2009), with the Springer notice."
keywords: ["flow updating", "distributed aggregation", "averaging", "gossip-based aggregation", "fault tolerance", "message loss", "idempotent messages", "push-sum", "network size estimation", "wireless sensor networks"]
abstract: |
  Data aggregation plays an important role in the design of scalable systems, allowing the determination of meaningful system-wide properties to direct the execution of distributed applications. In the particular case of wireless sensor networks, data collection is often only practicable if aggregation is performed. Several aggregation algorithms have been proposed in the last few years, exhibiting different properties in terms of accuracy, speed and communication tradeoffs. Nonetheless, existing approaches are found lacking in terms of fault tolerance. In this paper, we introduce a novel fault-tolerant averaging based data aggregation algorithm. It tolerates substantial message loss (link failures), while competing algorithms in the same class can be affected by a single lost message. The algorithm is based on manipulating flows (in the graph theoretical sense), that are updated using idempotent messages, providing it with unique robustness capabilities. Furthermore, evaluation results obtained by comparing it with other averaging approaches have revealed that it outperforms them in terms of time and message complexity.
bibtex: |
  @inproceedings{JesusBA09,
    author    = {Paulo Jesus and Carlos Baquero and Paulo S{\'{e}}rgio Almeida},
    title     = {Fault-Tolerant Aggregation by Flow Updating},
    booktitle = {Distributed Applications and Interoperable Systems, 9th {IFIP} {WG} 6.1 International Conference, {DAIS} 2009},
    series    = {Lecture Notes in Computer Science},
    volume    = {5523},
    pages     = {73--86},
    publisher = {Springer},
    year      = {2009},
    doi       = {10.1007/978-3-642-02164-0_6}
  }
---

## Summary

**Averaging** algorithms compute aggregates such as averages, sums and counts at every node, independently of the routing topology. Push-sum and DRG are examples. Setting the input to 1 at one node and 0 elsewhere gives an estimate of the **network size**. These algorithms move **"mass"** between nodes in messages, so a **single lost message loses mass** and the result converges to a wrong value.

This paper introduces **Flow Updating**.

- **Flows instead of mass.** The idea comes from flows in graph theory. Each node keeps its **initial input unchanged** and a **flow** value per neighbour, and computes its current estimate from its input minus the sum of its outgoing flows.
- **Idempotent messages.** Each message carries the sender's current flow to the receiver and its estimate. A later message supersedes an earlier one, so a lost message is repaired by the next one. Mass is never lost, and the algorithm **tolerates substantial message loss**.
- **Evaluation.** A synchronous round-based simulation with 1,000 nodes on random (Erdős–Rényi) and 2D/mesh topologies. Against push-sum and DRG, Flow Updating reaches a given accuracy in **fewer rounds and with fewer messages**, and stays correct under message loss that ruins the others.
- **Extensions sketched.** Removing a suspected neighbour's entries makes the algorithm tolerate permanent link and node failures, even under wrong suspicions, as well as network changes. A broadcast variant suits wireless sensor networks.

These directions were developed in [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}) (SRDS 2010; JPDC 2015) and [Flow-Updating Meets Mass-Distribution]({{ '/papers/flow-updating-meets-mass-distribution/' | relative_url }}) (OPODIS 2011; Distributed Computing 2017).

## Cite this paper for

- The **original Flow Updating algorithm** (2009): fault-tolerant distributed averaging using flows and idempotent messages.
- Showing that mass-based averaging (push-sum, DRG) is **fragile under message loss**, and how to avoid it.

## Related papers (Carlos Baquero and co-authors)

- [Dependability in Aggregation by Averaging]({{ '/papers/dependability-aggregation-averaging/' | relative_url }}). INForum 2009 (arXiv 2010), on how message loss, crashes and interleaving break mass conservation in averaging-based aggregation.
- [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}). JPDC 2015, the extended journal version.
- [Fault-Tolerant Aggregation: Flow-Updating Meets Mass-Distribution]({{ '/papers/flow-updating-meets-mass-distribution/' | relative_url }}). Distributed Computing 2017.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE COMST 2015.
- [Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes]({{ '/papers/extrema-propagation/' | relative_url }}). IEEE TPDS 2012.
