---
layout: paper
title: "The Problem with Embedded CRDT Counters and a Solution"
description: "Why CRDT counters embedded in maps (as in Riak DT) misbehave when a map entry is removed concurrently with updates, and a reset-wins counter built on a dot store and causal context that fixes it."
authors: ["Carlos Baquero", "Paulo Sérgio Almeida", "Carl Lerche"]
venue: "Proceedings of the 2nd Workshop on the Principles and Practice of Consistency for Distributed Data (PaPoC '16)"
venue_type: conference
firstpage: 1
lastpage: 3
year: 2016
pub_date: "2016/04"
publisher: "ACM"
doi: "10.1145/2911151.2911159"
pdf: /pdf/baquero2016-embedded-crdt-counters-papoc-authorversion.pdf
pdf_version: "Author's version (camera-ready, April 2016), posted for personal use with the ACM notice."
keywords: ["CRDT", "counters", "embedded counters", "CRDT maps", "reset", "resettable counter", "reset-wins counter", "observed-reset anomaly", "dot store", "causal context", "Riak DT", "eventual consistency"]
abstract: |
  Conflict-free Replicated Data Types (CRDTs) can simplify the design of deterministic eventual consistency. Considering the several CRDTs that have been deployed in production systems, counters are apparently simple ones, with a straightforward inc/dec/read API, but can require complex implementations and several variants have been specified and coded. Unlike sets and registers, that can be adapted to operate inside maps, current counter approaches exhibit anomalies when embedded in maps. Here, we illustrate the anomaly and propose a solution, based on a new counter model and implementation.
bibtex: |
  @inproceedings{BaqueroAL16,
    author    = {Carlos Baquero and Paulo S{\'{e}}rgio Almeida and Carl Lerche},
    title     = {The problem with embedded {CRDT} counters and a solution},
    booktitle = {Proceedings of the 2nd Workshop on the Principles and Practice of Consistency for Distributed Data, PaPoC@EuroSys 2016},
    pages     = {1--3},
    publisher = {{ACM}},
    year      = {2016},
    doi       = {10.1145/2911151.2911159}
  }
---

## Summary

CRDT **maps**, as in Riak, let applications compose replicated objects: keys map to embedded sets, registers, flags, counters or nested maps. Removing a key should behave like a **reset** of the embedded object: it should undo all operations observed before the removal. Implementations do this efficiently with a causal context shared by the whole map, so they need no per-key tombstones. Sets and registers can be adapted to work this way, but **counters cannot**. This short paper describes the anomaly and fixes it.

- **The observed-reset anomaly.** Replica *m1* increments a counter by 2, and the state reaches *m2*. Then *m1* increments by 3 while *m2* concurrently removes the entry. After merging, the result should be 3, keeping only the increment the removal had not observed. Existing counters, including **Riak DT counters**, give 5 instead: the reset fails to undo the observed increment by 2. The paper notes that this limitation was known in Riak DT and had remained open.
- **A reset-wins counter.** The new counter's state is a **dot store**, which maps globally unique dots (replica id, sequence number) to positive/negative partial counts, plus a **causal context** (essentially a version vector).
  - Updates go to the replica's current dot. A *fresh* operation can start a new one.
  - *Reset* empties the dot store and keeps the causal context.
  - The join keeps entries present in both states, and entries present in only one state only if the other state's causal context has not seen their dot.

  When the counter is embedded in a map and shares the map's causal context, removing the key correctly removes all of its state.
- **Semantic trade-off.** The design is cheap under **reset-wins** semantics. An **add-wins** variant, where updates concurrent with a reset survive, can be obtained by calling *fresh()*, at a metadata cost that grows with the number of observed fresh calls until the next reset. Calling *fresh()* only after shipping the state to other replicas is enough to get the ideal semantics.

## Cite this paper for

- The **anomaly of CRDT counters embedded in maps**, where removing an entry concurrently with updates does not undo observed increments, as in Riak DT counters.
- A **resettable, reset-wins CRDT counter** based on a **dot store and a causal context**, which can be embedded in maps.
- The **reset-wins versus add-wins trade-off** for counter resets and its metadata cost.

## Implementations

- Reference C++ implementations of the proposed counter (`rwcounter`) and of the Riak DT-style counter (`ccounter`) are in [delta-enabled-crdts](https://github.com/CBaquero/delta-enabled-crdts), as cited in the paper.

## Related papers (Carlos Baquero and co-authors)

- [Compact Resettable Counters through Causal Stability]({{ '/papers/compact-resettable-counters/' | relative_url }}). Younes, Almeida, Baquero. PaPoC 2017, a follow-up.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018, which develops dot stores, causal contexts and composable maps.
- [Scalable Eventually Consistent Counters over Unreliable Networks]({{ '/papers/scalable-eventually-consistent-counters/' | relative_url }}). Distributed Computing 2019.
- [Composition in State-based Replicated Data Types]({{ '/papers/composition-state-based-replicated-data-types/' | relative_url }}). Bulletin of the EATCS 2017.
