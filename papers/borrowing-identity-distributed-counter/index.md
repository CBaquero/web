---
layout: paper
title: "Borrowing an Identity for a Distributed Counter"
description: "Work-in-progress report introducing the Borrow-Counter, a causal CRDT counter in which permanent nodes lend dots to transient nodes and later absorb their increments, so the counter's size grows with active nodes rather than all nodes that ever updated it."
authors: ["Vitor Enes", "Carlos Baquero", "Paulo Sérgio Almeida", "João Leitão"]
venue: "Proceedings of the 3rd International Workshop on Principles and Practice of Consistency for Distributed Data (PaPoC '17)"
venue_type: conference
firstpage: 1
lastpage: 3
year: 2017
pub_date: "2017/04"
publisher: "ACM"
doi: "10.1145/3064889.3064894"
pdf: /pdf/enes2017-borrowing-identity-counter-papoc-authorversion.pdf
pdf_version: "Author's version (camera-ready, April 2017), posted for personal use with the ACM notice."
keywords: ["CRDT", "counters", "Borrow-Counter", "causal CRDTs", "dot store", "causal context", "node retirement", "transient nodes", "identity explosion", "scalability", "edge computing"]
abstract: |
  Conflict-free Replicated Data Types (CRDTs) are data abstractions (registers, counters, sets, maps, among others) that provide a relaxed consistency model called Eventual Consistency. Current designs for CRDT counters do not scale, having a size linear with the number of both active and retired nodes (i.e., nodes that leave the system permanently after previously manipulating the value of the counter). In this paper we present a new counter design called Borrow-Counter, that provides a mechanism for the retirement of transient nodes, keeping the size of the counter linear with the number of active nodes.
bibtex: |
  @inproceedings{EnesBAL17,
    author    = {Vitor Enes and Carlos Baquero and Paulo S{\'{e}}rgio Almeida and Jo{\~{a}}o Leit{\~{a}}o},
    title     = {Borrowing an Identity for a Distributed Counter: Work in progress report},
    booktitle = {Proceedings of the 3rd International Workshop on Principles and Practice of Consistency for Distributed Data, PaPoC@EuroSys 2017},
    pages     = {1--3},
    publisher = {{ACM}},
    year      = {2017},
    doi       = {10.1145/3064889.3064894}
  }
---

## Summary

A G-Counter CRDT keeps one entry per node that ever incremented it. This makes it robust to message loss and duplication, but its size grows with **every node that ever took part, including nodes that have left for good**. [Handoff Counters]({{ '/papers/scalable-eventually-consistent-counters/' | relative_url }}) solve this, but are considerably more complex than a typical CRDT. This short work-in-progress report proposes a simpler design, the **Borrow-Counter**.

- **Two kinds of nodes.** **Permanent** nodes (e.g., data-center servers) last as long as the system. **Transient** nodes (e.g., end clients) join temporarily.
- **A causal CRDT.** The counter is built from a dot store and a causal context, as in [delta-state CRDTs]({{ '/papers/delta-state-crdts/' | relative_url }}). Its state maps each node id to a set of dots, and each dot holds an *(inactive flag, count)* pair.
- **Borrowed identities.** A permanent node creates a dot for itself, and can also create dots that it **lends to transient nodes**. A node increments the count on one of its active dots.
- **Retirement and transfer.** A transient node **retires** by marking its dots inactive. The flag can only go from active to inactive, so the node gives up any further increments on those dots. A permanent node then **transfers** the inactive dots' counts into its own entry and removes them. The causal context ensures the removed entries do not reappear.

The result keeps the counter's size **linear in the number of active nodes**. The report contrasts this with escrow-based Bounded Counters, whose state still grows with every node that updated the counter. It suggests the design as a starting point for CRDTs suited to systems with many replicas, such as edge or client-side replication and partial replication.

## Cite this paper for

- The **Borrow-Counter**, a CRDT counter that supports **retiring transient nodes** and garbage-collecting their entries.
- Avoiding **identity explosion** in CRDT counters with a simple **permanent/transient** two-layer design, as a lighter alternative to Handoff Counters.
- Using **causal CRDTs** (dot stores and causal contexts) to transfer state between replicas safely.

## Related papers (Carlos Baquero and co-authors)

- [Scalable Eventually Consistent Counters over Unreliable Networks]({{ '/papers/scalable-eventually-consistent-counters/' | relative_url }}). Distributed Computing 2019, Handoff Counters.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018, which introduces causal CRDTs.
- [Exactly-Once Quantity Transfer]({{ '/papers/exactly-once-quantity-transfer/' | relative_url }}). SRDS Workshops 2015.
- [The Problem with Embedded CRDT Counters and a Solution]({{ '/papers/embedded-crdt-counters/' | relative_url }}). PaPoC 2016.
