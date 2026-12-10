---
layout: paper
title: "Efficient State-based CRDTs by Delta-Mutation"
description: "The conference paper that introduced delta-state CRDTs (δ-CRDTs): δ-mutators return small delta-states that are joined locally and remotely, giving state-based CRDTs small messages over unreliable channels."
authors: ["Paulo Sérgio Almeida", "Ali Shoker", "Carlos Baquero"]
venue: "Networked Systems (NETYS 2015)"
venue_type: conference
series: "Lecture Notes in Computer Science, vol. 9466"
firstpage: 62
lastpage: 76
year: 2015
pub_date: "2015"
publisher: "Springer"
doi: "10.1007/978-3-319-26850-7_5"
pdf: /pdf/almeida2015-delta-mutation-netys-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, April 2015), with the Springer notice linking to the final authenticated version."
other_versions:
  - label: "Journal version: Delta State Replicated Data Types (JPDC 2018)"
    url: "/web/papers/delta-state-crdts/"
  - label: "Technical report version: arXiv:1410.2803"
    url: "https://arxiv.org/abs/1410.2803"
keywords: ["delta-state CRDTs", "δ-CRDT", "delta-mutators", "state-based CRDTs", "CRDT", "conflict-free replicated data types", "anti-entropy", "causal consistency", "delta-intervals", "join-semilattice", "observed-remove set", "multi-value register", "eventual consistency"]
abstract: |
  CRDTs are distributed data types that make eventual consistency of a distributed object possible and non ad-hoc. Specifically, state-based CRDTs ensure convergence through disseminating the entire state, that may be large, and merging it to other replicas; whereas operation-based CRDTs disseminate operations (i.e., small states) assuming an exactly-once reliable dissemination layer. We introduce Delta State Conflict-Free Replicated Datatypes (δ-CRDT) that can achieve the best of both worlds: small messages with an incremental nature, disseminated over unreliable communication channels. This is achieved by defining δ-mutators to return a delta-state, typically with a much smaller size than the full state, that is joined to both: local and remote states. We introduce the δ-CRDT framework, and we explain it through establishing a correspondence to current state-based CRDTs. In addition, we present an anti-entropy algorithm that ensures causal consistency, and two δ-CRDT specifications of well-known replicated datatypes.
bibtex: |
  @inproceedings{AlmeidaSB15,
    author    = {Paulo S{\'{e}}rgio Almeida and Ali Shoker and Carlos Baquero},
    title     = {Efficient State-Based {CRDTs} by Delta-Mutation},
    booktitle = {Networked Systems - Third International Conference, {NETYS} 2015},
    series    = {Lecture Notes in Computer Science},
    volume    = {9466},
    pages     = {62--76},
    publisher = {Springer},
    year      = {2015},
    doi       = {10.1007/978-3-319-26850-7_5}
  }
---

## Summary

**State-based CRDTs** converge by shipping their entire state and merging it with a join, which is idempotent, commutative and associative. They therefore tolerate message loss, duplication and reordering, but messages grow with the state, which is a problem for large objects such as sets and maps. **Operation-based CRDTs** send small messages but need exactly-once, usually causal, delivery.

This paper introduces **delta-state CRDTs (δ-CRDTs)**, which aim for the best of both:

- Each mutator gets a **δ-mutator** that returns a **delta-state**: a small state capturing the effect of the update. The delta is joined into the local state and can be buffered, combined with other deltas, and **shipped instead of the full state**. Since deltas are states, joining them stays idempotent and works over **unreliable channels**.
- A δ-CRDT is defined as a **delta-state decomposition** of an existing state-based CRDT: applying a mutator equals joining the state with the corresponding delta. Existing designs therefore keep their semantics.
- Deltas are state fragments, so applying them out of order can break semantics that rely on causality. The paper introduces **delta-intervals** and a **causal delta-merging condition**. It gives an **anti-entropy algorithm** under which joining delta-intervals has the same effect as shipping the whole state, which ensures **causal consistency**.
- Example specifications include a counter, an **optimized add-wins observed-remove set**, and a new **optimized multi-value register** with less metadata. A C++ reference library provides δ-CRDT versions of many datatypes.

The [journal version]({{ '/papers/delta-state-crdts/' | relative_url }}), "Delta State Replicated Data Types" (JPDC 2018), extends this work with more anti-entropy algorithms, dot stores and causal contexts, and further datatypes, including composable maps.

## Cite this paper for

- The **original introduction of delta-state CRDTs (δ-CRDTs)** and **δ-mutators**. For the full framework, the journal version is usually cited alongside it.
- State-based replication with **small delta messages over unreliable channels**, as a **delta-state decomposition** of standard CRDTs.
- **Delta-intervals** and the **causal delta-merging condition** for causally consistent anti-entropy with deltas.

## Implementations

- [delta-enabled-crdts](https://github.com/CBaquero/delta-enabled-crdts), the C++ reference library cited in the paper, with delta-mutators for many datatypes.
- Systems adopting delta-state CRDTs, such as Akka Distributed Data and the Elixir DeltaCrdt library, cite the journal version. See [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}#use-in-practice).

## Related papers (Carlos Baquero and co-authors)

- [Efficient State-based CRDTs by Decomposition]({{ '/papers/efficient-state-based-crdts-decomposition/' | relative_url }}). PaPEC 2014, the earlier work-in-progress report.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018, the extended journal version.
- [Efficient Synchronization of State-based CRDTs]({{ '/papers/efficient-synchronization-state-based-crdts/' | relative_url }}). ICDE 2019.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). DAIS 2014.
