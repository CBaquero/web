---
layout: paper
title: "Efficient State-based CRDTs by Decomposition"
description: "Two-page work-in-progress report that first introduced delta state-based CRDTs (δ-CRDTs): δ-mutators produce small deltas that are joined and shipped instead of the full state, later developed in the NETYS 2015 and JPDC 2018 papers."
authors: ["Paulo Sérgio Almeida", "Ali Shoker", "Carlos Baquero"]
venue: "Proceedings of the First Workshop on Principles and Practice of Eventual Consistency (PaPEC '14)"
venue_type: conference
firstpage: 1
lastpage: 2
year: 2014
pub_date: "2014/04"
publisher: "ACM"
doi: "10.1145/2596631.2596634"
pdf: /pdf/almeida2014-crdts-by-decomposition-papec-authorversion.pdf
pdf_version: "Author's version (camera-ready, April 2014), posted for personal use with the ACM notice. The DOI printed in the paper's footer is truncated; the notice at the top gives the correct one."
keywords: ["CRDT", "delta-state CRDTs", "δ-CRDT", "δ-mutators", "state-based CRDTs", "join decomposition", "eventual consistency", "replication", "communication overhead"]
abstract: |
  Eventual consistency is a relaxed consistency model used in large-scale distributed systems that seek better availability when consistency can be delayed. CRDTs are distributed data types that make eventual consistency of a distributed object possible and non ad-hoc. Specifically, state-based CRDTs achieve this through shipping the entire replica state that is, eventually, merged to other replicas ensuring convergence. This imposes a large communication overhead when the replica size or the number of replicas gets larger. In this work, we introduce a decomposable version of state-based CRDTs, called Delta State-based CRDTs (δ-CRDT). A δ-CRDT is viewed as a join of multiple fine-grained CRDTs of the same type, called deltas (δ). The deltas are produced by applying δ-mutators, on a replica state, which are modified versions of the original CRDT mutators. This makes it possible to ship small deltas (or batches) instead of shipping the entire state. The challenges are to make the join of deltas equivalent to the join of the entire object in classical state-based CRDTs, and to find a way to derive the δ-mutators. We address this challenge in this work, and we explore the minimal requirements that a communication algorithm must offer according to the guarantees provided by the underlying messaging middleware.
bibtex: |
  @inproceedings{AlmeidaSB14,
    author    = {Paulo S{\'{e}}rgio Almeida and Ali Shoker and Carlos Baquero},
    title     = {Efficient state-based {CRDTs} by decomposition},
    booktitle = {Proceedings of the First Workshop on Principles and Practice of Eventual Consistency, PaPEC@EuroSys 2014},
    pages     = {1--2},
    publisher = {{ACM}},
    year      = {2014},
    doi       = {10.1145/2596631.2596634}
  }
---

## Summary

State-based CRDTs converge by shipping the **entire replica state** and merging it with a join. That gets expensive as states grow, for example a counter with many replicas, or a grow-only set or OR-Set with many elements. This two-page work-in-progress report is the first presentation of **delta state-based CRDTs (δ-CRDTs)**.

- **Decomposition into deltas.** A δ-CRDT state is viewed as the join of many fine-grained states of the same type, called **deltas**.
- **δ-mutators.** Each mutator gets a derived version that returns only the **delta**: the change it makes to the state. Deltas can be joined locally into batches and **shipped instead of the full state**. The receiver joins them into its own state.
- **Challenges identified.**
  - Joining shipped deltas must have the same effect as shipping and joining the whole state.
  - There must be a way to derive δ-mutators from the original mutators.
  - The guarantees the messaging middleware must provide for a dissemination algorithm need to be worked out.

These ideas were developed in [Efficient State-based CRDTs by Delta-Mutation]({{ '/papers/efficient-state-based-crdts-delta-mutation/' | relative_url }}) (NETYS 2015) and [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}) (JPDC 2018). Cite those papers for the full framework.

## Cite this paper for

- The **first presentation of delta state-based CRDTs (δ-CRDTs)** and δ-mutators (2014).
- The idea of **decomposing state-based CRDTs** to ship small deltas instead of full states.

## Related papers (Carlos Baquero and co-authors)

- [Efficient State-based CRDTs by Delta-Mutation]({{ '/papers/efficient-state-based-crdts-delta-mutation/' | relative_url }}). NETYS 2015, the first full paper on δ-CRDTs.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018, the journal version.
- [Join Decompositions for Efficient Synchronization of CRDTs after a Network Partition]({{ '/papers/join-decompositions-crdt-synchronization/' | relative_url }}). PMLDC 2016.
- [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). DAIS 2014, the operation-based counterpart from the same year.
