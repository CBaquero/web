---
layout: paper
title: "Join Decompositions for Efficient Synchronization of CRDTs after a Network Partition"
description: "Work-in-progress report introducing join-irreducible decompositions of state-based CRDT states, used to compute minimal deltas when replicas resynchronize after a partition (state-driven and digest-driven), without adding metadata to CRDTs."
authors: ["Vitor Enes", "Carlos Baquero", "Paulo Sérgio Almeida", "Ali Shoker"]
venue: "First Workshop on Programming Models and Languages for Distributed Computing (PMLDC '16)"
venue_type: conference
firstpage: 1
lastpage: 3
year: 2016
pub_date: "2016/07"
publisher: "ACM"
doi: "10.1145/2957319.2957374"
pdf: /pdf/enes2016-join-decompositions-pmldc-authorversion.pdf
pdf_version: "Author's version (camera-ready, June 2016), posted for personal use with the ACM notice."
keywords: ["join decompositions", "join-irreducible elements", "state-based CRDTs", "delta-state CRDTs", "synchronization", "anti-entropy", "network partition", "digest-driven synchronization", "lattices", "CRDT"]
abstract: |
  State-based CRDTs allow updates on local replicas without remote synchronization. Once these updates are propagated, possible conflicts are resolved deterministically across all replicas. δ-CRDTs bring significant advantages in terms of the size of messages exchanged between replicas during normal operation. However, when a replica joins the system after a network partition, it needs to receive the updates it missed and propagate the ones performed locally. Current systems solve this by exchanging the full state bidirectionally or by storing additional metadata along the CRDT. We introduce the concept of join-decomposition for state-based CRDTs, a technique orthogonal and complementary to delta-mutation, and propose two synchronization methods that reduce the amount of information exchanged, with no need to modify current CRDT definitions.
bibtex: |
  @inproceedings{EnesBAS16,
    author    = {Vitor Enes and Carlos Baquero and Paulo S{\'{e}}rgio Almeida and Ali Shoker},
    title     = {Join Decompositions for Efficient Synchronization of {CRDTs} after a Network Partition: Work in progress report},
    booktitle = {First Workshop on Programming Models and Languages for Distributed Computing, PMLDC@ECOOP 2016},
    pages     = {1--3},
    publisher = {{ACM}},
    year      = {2016},
    doi       = {10.1145/2957319.2957374}
  }
---

## Summary

[Delta-state CRDTs]({{ '/papers/delta-state-crdts/' | relative_url }}) keep messages small during normal operation, but the metadata that tracks which deltas each peer still needs is discarded after a long partition. A replica that comes back then usually exchanges **full states** with its peers. Alternatives such as Δ-CRDTs extend CRDTs with extra metadata to compute the missing delta.

This short work-in-progress report proposes a technique that needs **no extra metadata** and **no change to CRDT definitions**:

- **Join decompositions.** A set *D* of states is a join-decomposition of a state *r* if the join of *D* is *r* and no element is redundant. An element is **join-irreducible** if it cannot be obtained as the join of two other elements. The report gives decomposition functions for common CRDTs: G-Counters and PN-Counters (one entry per replica) and the add-wins set (one element per supporting dot, plus the dots of removed elements).
- **State-driven synchronization.** Given the remote state *b*, a replica computes the minimal delta as the join of the elements of its own state's decomposition that **strictly inflate** *b*, and sends only that.
- **Digest-driven synchronization.** The remote replica sends only a smaller, **datatype-specific digest** of its state, for example the active dots and causal context of an add-wins set. A type-specific inflation test then selects the elements to send.

The ideas are developed and evaluated in the later paper [Efficient Synchronization of State-based CRDTs]({{ '/papers/efficient-synchronization-state-based-crdts/' | relative_url }}) (ICDE 2019).

## Cite this paper for

- The first application of **join-irreducible decompositions** to state-based CRDTs.
- Computing **minimal deltas** for CRDT resynchronization **after a network partition**, without extra per-object metadata.
- **State-driven and digest-driven** synchronization schemes for state-based CRDTs.

## Implementations

- Join decompositions are implemented in the Erlang CRDT library [lasp-lang/types](https://github.com/lasp-lang/types), as cited in the paper.

## Related papers (Carlos Baquero and co-authors)

- [ConflictSync: Bandwidth Efficient Synchronization of Divergent State]({{ '/papers/conflictsync/' | relative_url }}). PaPoC 2026, set reconciliation over join decompositions with Bloom filters and rateless IBLTs.
- [Efficient Synchronization of State-based CRDTs]({{ '/papers/efficient-synchronization-state-based-crdts/' | relative_url }}). ICDE 2019, the full development of this work.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018.
- [Practical Evaluation of the Lasp Programming Model at Large Scale]({{ '/papers/lasp-large-scale-evaluation/' | relative_url }}). PPDP 2017.
- [Composition in State-based Replicated Data Types]({{ '/papers/composition-state-based-replicated-data-types/' | relative_url }}). Bulletin of the EATCS 2017.
