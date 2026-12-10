---
layout: paper
title: "Compact Resettable Counters through Causal Stability"
description: "A resettable operation-based (pure op-based) CRDT counter with the standard inc/reset/value API, whose state is compacted by causal stability into an integer plus the set of not-yet-stable increments."
authors: ["Georges Younes", "Paulo Sérgio Almeida", "Carlos Baquero"]
venue: "Proceedings of the 3rd International Workshop on Principles and Practice of Consistency for Distributed Data (PaPoC '17)"
venue_type: conference
firstpage: 1
lastpage: 3
year: 2017
pub_date: "2017/04"
publisher: "ACM"
doi: "10.1145/3064889.3064892"
pdf: /pdf/younes2017-compact-resettable-counters-papoc-authorversion.pdf
pdf_version: "Author's version (camera-ready, April 2017), posted for personal use with the ACM notice."
keywords: ["CRDT", "resettable counter", "operation-based CRDTs", "pure operation-based CRDTs", "causal stability", "PO-Log", "multiset", "reset", "embedded counters", "tagged reliable causal broadcast", "eventual consistency"]
abstract: |
  Conflict-free Data Types (CRDTs) were designed to automatically resolve conflicts in eventually consistent systems. Different CRDTs were designed in both operation-based and state-based flavors such as Counters, Sets, Registers, Maps, etc. In a previous paper, Baquero et al. presented the problem with embedded CRDT counters and a solution, covering state-based counters that can be embedded in maps, but needing an ad-hoc extension to the standard counter API. Here, we present a resettable operation-based counter design, with the standard simple API and small state, through a causal-stability-based state compaction.
bibtex: |
  @inproceedings{YounesAB17,
    author    = {Georges Younes and Paulo S{\'{e}}rgio Almeida and Carlos Baquero},
    title     = {Compact Resettable Counters through Causal Stability},
    booktitle = {Proceedings of the 3rd International Workshop on Principles and Practice of Consistency for Distributed Data, PaPoC@EuroSys 2017},
    pages     = {1--3},
    publisher = {{ACM}},
    year      = {2017},
    doi       = {10.1145/3064889.3064892}
  }
---

## Summary

Counters embedded in CRDT maps need a **reset**, so that removing a map entry discards the increments it observed. The [earlier state-based solution]({{ '/papers/embedded-crdt-counters/' | relative_url }}) has reset-wins semantics by default and needs a special *fresh* operation to protect increments from concurrent resets. This short paper gives an **operation-based** design that keeps the **standard API** and a **small state**.

- **Why plain op-based counters cannot reset.** A pure op-based G-Counter is just an integer, since increments commute and are delivered exactly once. A reset does not commute with concurrent increments. Setting the value to zero diverges, and subtracting the local value double-counts when resets are concurrent.
- **A naive resettable counter.** Using the [pure operation-based framework]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}), the state is a **PO-Log** of timestamped increments. A reset discards the increments in its causal past, and concurrent increments survive. This gives the intended semantics, but the state grows with every increment.
- **Compaction through causal stability.** Once an increment's timestamp is **causally stable**, meaning all later deliveries will causally follow it, its timestamp is replaced by ⊥. The PO-Log becomes a **multiset**, so stable increments merge into a single element with a multiplicity.
- **Concrete implementation.** The state is just **an integer *n* plus the set of not-yet-stable increment timestamps**. Stabilization increments *n* and drops the timestamp. A reset sets *n* to 0 and drops the timestamps in its causal past. The value is *n* plus the size of the set.

The paper also shows how to get the alternative semantics, where a reset also cancels concurrent increments. It suggests defining the PO-Log as a multiset in the pure op-based model in general.

## Cite this paper for

- A **compact resettable counter** in the **pure operation-based CRDT** model, with the standard API and observed-reset semantics (concurrent increments survive).
- Using **causal stability** to compact operation logs, and making the **PO-Log a multiset** so that stable operations are not lost.
- Counters that can be **embedded in CRDT maps** and reset when an entry is removed.

## Use in practice

- **AntidoteDB**: the [antidote_crdt](https://github.com/AntidoteDB/antidote_crdt) library includes a resettable "fat counter" ([`antidote_crdt_counter_fat`](https://github.com/AntidoteDB/antidote_crdt/blob/master/src/antidote_crdt_counter_fat.erl)) whose source links to this paper.

## Related papers (Carlos Baquero and co-authors)

- [The Problem with Embedded CRDT Counters and a Solution]({{ '/papers/embedded-crdt-counters/' | relative_url }}). PaPoC 2016, the state-based predecessor.
- [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). DAIS 2014, the pure op-based framework and causal stability.
- [Scalable Eventually Consistent Counters over Unreliable Networks]({{ '/papers/scalable-eventually-consistent-counters/' | relative_url }}). Distributed Computing 2019.
