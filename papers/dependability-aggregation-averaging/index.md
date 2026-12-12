---
layout: paper
title: "Dependability in Aggregation by Averaging"
description: "Paper presented at INForum 2009 (arXiv 2010) showing that averaging-based distributed aggregation algorithms, often considered robust, break their key invariant, mass conservation, under realistic conditions. It analyses Push-Sum, Push-Pull Gossip and Distributed Random Grouping under asynchrony, message loss and node crashes, and finds that each needs extra mechanisms, at some cost in performance, to stay correct. Push-Pull Gossip fails to converge to the true value even in synchronous operation, because concurrent exchanges interleave. Two corrected versions are proposed and simulated. Push-Pull Back Cancellation reflects interfering messages so they cause no update. Push-Pull Ordered Wait buffers them so every contribution counts. Both converge correctly but more slowly, and Ordered Wait keeps message overhead similar to the original."
authors: ["Paulo Jesus", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "INForum 2009 (Simpósio de Informática); arXiv:1011.6596 [cs.DC]"
venue_type: preprint
year: 2010
pub_date: "2010/11/30"
publisher: "arXiv"
report_number: "arXiv:1011.6596"
arxiv_id: "1011.6596"
doi: "10.48550/arXiv.1011.6596"
pdf: /pdf/jesus2010-dependability-aggregation-averaging-arxiv.pdf
pdf_version: "Authors' version (arXiv v1, 30 November 2010) of the paper presented at INForum 2009."
other_versions:
  - label: "arXiv abstract page: arXiv:1011.6596"
    url: "https://arxiv.org/abs/1011.6596"
keywords: ["distributed aggregation", "averaging", "gossip protocols", "Push-Sum", "Push-Pull Gossip", "Distributed Random Grouping", "mass conservation", "fault tolerance", "message loss", "node crashes", "asynchrony", "dependability"]
abstract: |
  Aggregation is an important building block of modern distributed applications, allowing the determination of meaningful properties (e.g. network size, total storage capacity, average load, majorities, etc.) that are used to direct the execution of the system. However, the majority of the existing aggregation algorithms exhibit relevant dependability issues, when prospecting their use in real application environments. In this paper, we reveal some dependability issues of aggregation algorithms based on iterative averaging techniques, giving some directions to solve them. This class of algorithms is considered robust (when compared to common tree-based approaches), being independent from the used routing topology and providing an aggregation result at all nodes. However, their robustness is strongly challenged and their correctness often compromised, when changing the assumptions of their working environment to more realistic ones. The correctness of this class of algorithms relies on the maintenance of a fundamental invariant, commonly designated as "mass conservation". We will argue that this main invariant is often broken in practical settings, and that additional mechanisms and modifications are required to maintain it, incurring in some degradation of the algorithms performance. In particular, we discuss the behavior of three representative algorithms Push-Sum Protocol, Push-Pull Gossip protocol and Distributed Random Grouping under asynchronous and faulty (with message loss and node crashes) environments. More specifically, we propose and evaluate two new versions of the Push-Pull Gossip protocol, which solve its message interleaving problem (evidenced even in a synchronous operation mode).
bibtex: |
  @misc{JesusBA10dependability,
    author        = {Paulo Jesus and Carlos Baquero and Paulo S{\'e}rgio Almeida},
    title         = {Dependability in Aggregation by Averaging},
    year          = {2010},
    eprint        = {1011.6596},
    archivePrefix = {arXiv},
    primaryClass  = {cs.DC},
    note          = {Presented at INForum 2009},
    doi           = {10.48550/arXiv.1011.6596}
  }
---

## Summary

Averaging-based aggregation algorithms let every node of a network estimate global properties, such as network size, total storage capacity, average load or majorities. Each node repeatedly averages its value with neighbours. They are usually considered **more robust than tree-based aggregation**, because they need no particular routing topology and give a result at every node. This paper shows that the robustness depends on idealized assumptions.

- **The invariant.** Correctness rests on **mass conservation**: the sum of the nodes' values must stay constant during execution. Under realistic conditions (**asynchrony, message loss, node crashes**), this invariant is often broken.
- **Three algorithms examined.**
  - **Push-Sum** (Kempe et al.);
  - **Push-Pull Gossip** (Jelasity et al.);
  - **Distributed Random Grouping** (Chen et al.).

  All three show dependability issues that compromise correctness in practical settings. Each needs extra mechanisms to tolerate faults, and these **degrade performance**.
- **Case study: Push-Pull Gossip.** It is the only one of the three that **fails to converge to the true value even in synchronous operation**, because concurrent push-pull exchanges **interleave** and break mass conservation. Two fixes are proposed:
  - **Push-Pull Back Cancellation (PPBC):** while awaiting its pull reply, a node answers other incoming pushes by reflecting their value back, so no interfering update happens.
  - **Push-Pull Ordered Wait (PPOW):** interfering messages are buffered and processed in order, so all contributions count.
- **Results (simulation).** Both variants restore correct convergence, at some cost in convergence speed. PPOW does better than PPBC, with message overhead similar to the original algorithm.
- **Context.** This analysis belongs to the same line of work as the authors' **Flow Updating** algorithm, an averaging approach based on idempotent flow updates that tolerates message loss and node crashes.

## Cite this paper for

- **Mass conservation as the fragile invariant of averaging-based aggregation**, and how asynchrony, message loss and crashes break it.
- **Dependability analysis of Push-Sum, Push-Pull Gossip and Distributed Random Grouping** under realistic conditions.
- **The message-interleaving flaw in Push-Pull Gossip**, and two corrected variants (Back Cancellation and Ordered Wait).

## Related papers (Carlos Baquero and co-authors)

- [A Study on Aggregation by Averaging Algorithms]({{ '/papers/study-aggregation-averaging-algorithms/' | relative_url }}). EuroSys 2007 poster abstract, with Paulo Jesus and Paulo Sérgio Almeida, the first comparison of push-sum, push-pull and DRG, which found that push-pull can lose mass under message-level interleaving.
- [Fault-Tolerant Aggregation by Flow Updating]({{ '/papers/fault-tolerant-aggregation-flow-updating/' | relative_url }}). DAIS 2009, the same authors' fault-tolerant alternative to mass-conserving averaging.
- [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}). Journal of Parallel and Distributed Computing 2015, the extended Flow Updating work.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE Communications Surveys & Tutorials 2015, which places averaging algorithms and their fault-tolerance issues in context.
