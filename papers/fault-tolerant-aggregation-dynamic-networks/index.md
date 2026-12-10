---
layout: paper
title: "Fault-Tolerant Aggregation for Dynamic Networks"
description: "Extends Flow Updating, a distributed averaging algorithm immune to message loss, to dynamic networks: neighbour entries are added or removed as nodes join, leave or crash, so estimates track network size continuously under churn and 40% message loss without restarts, outperforming Push-Pull Gossiping."
authors: ["Paulo Jesus", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "2010 29th IEEE Symposium on Reliable Distributed Systems (SRDS)"
venue_type: conference
firstpage: 37
lastpage: 43
year: 2010
pub_date: "2010/10"
publisher: "IEEE"
doi: "10.1109/SRDS.2010.13"
pdf: /pdf/jesus2010-flow-updating-dynamic-srds-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, July 2010), with the IEEE notice. It runs to 8 pages because of the authors' formatting; the published version has 7."
other_versions:
  - label: "Extended journal version: Flow Updating, JPDC 2015"
    url: "/web/papers/flow-updating/"
keywords: ["flow updating", "distributed aggregation", "averaging", "gossip-based aggregation", "fault tolerance", "dynamic networks", "churn", "node crashes", "message loss", "network size estimation", "self-stabilization"]
abstract: |
  Data aggregation is a fundamental building block of modern distributed systems. Averaging based approaches, commonly designated gossip-based, are an important class of aggregation algorithms as they allow all nodes to produce a result, converge to any required accuracy, and work independently from the network topology. However, existing approaches exhibit many dependability issues when used in faulty and dynamic environments. This paper extends our own technique, Flow Updating, which is immune to message loss, to operate in dynamic networks, improving its fault tolerance characteristics. Experimental results show that the novel version of Flow Updating vastly outperforms previous averaging algorithms; it self adapts to churn without requiring any periodic restart, supporting node crashes and high levels of message loss.
bibtex: |
  @inproceedings{JesusBA10,
    author    = {Paulo Jesus and Carlos Baquero and Paulo S{\'{e}}rgio Almeida},
    title     = {Fault-Tolerant Aggregation for Dynamic Networks},
    booktitle = {29th {IEEE} Symposium on Reliable Distributed Systems, {SRDS} 2010},
    pages     = {37--43},
    publisher = {{IEEE} Computer Society},
    year      = {2010},
    doi       = {10.1109/SRDS.2010.13}
  }
---

## Summary

Averaging (gossip-based) aggregation lets every node estimate global properties, such as network size, totals or averages, to any desired accuracy and independently of the topology. In practice, existing averaging algorithms break under **message loss and node crashes**, and handle **churn** only through periodic restarts. [Flow Updating]({{ '/papers/fault-tolerant-aggregation-flow-updating/' | relative_url }}) (DAIS 2009) already made averaging immune to message loss, by exchanging idempotent **flows** instead of "mass", but only on static networks.

This paper extends **Flow Updating to dynamic networks**.

- **Dynamic membership.** Each node keeps a flow and an estimate per neighbour. A **failure detector** gives each node its current set of neighbours. The node **removes** the entries of neighbours that have left or are suspected to have crashed, and **adds** entries for new neighbours. The flows then re-converge to the aggregate over the current participants, so no restart is needed. This gives the algorithm self-stabilizing behaviour.
- **Evaluation.** A synchronous round-based simulation computing COUNT, which is network-size estimation and the hardest case. Random (Erdős–Rényi) and 2D/mesh topologies start with 1,000 nodes, under abrupt membership changes, continuous churn and message loss. The baseline is Push-Pull Gossiping.
- **Results.** Flow Updating **adapts continuously** to abrupt and gradual changes in network size and clearly outperforms the baseline. It is **hardly affected by 40% message loss**, even in dynamic settings.

The authors argue that mass exchange should give way to idempotent flow management in faulty, dynamic environments. The extended journal version is [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}) (JPDC 2015).

## Cite this paper for

- **Flow Updating for dynamic networks**: fault-tolerant distributed averaging under churn, node crashes and message loss, without restarts (2010 conference version).
- Showing that gossip-based averaging algorithms are **vulnerable in faulty, dynamic environments**.

## Related papers (Carlos Baquero and co-authors)

- [Spectra: Robust Estimation of Distribution Functions in Networks]({{ '/papers/spectra-distribution-estimation/' | relative_url }}). DAIS 2012, which estimates distribution functions with a vector version of Flow Updating.
- [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}). JPDC 2015, the extended journal version.
- [Fault-Tolerant Aggregation by Flow Updating]({{ '/papers/fault-tolerant-aggregation-flow-updating/' | relative_url }}). DAIS 2009, the original algorithm.
- [Fault-Tolerant Aggregation: Flow-Updating Meets Mass-Distribution]({{ '/papers/flow-updating-meets-mass-distribution/' | relative_url }}). Distributed Computing 2017.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE COMST 2015.
