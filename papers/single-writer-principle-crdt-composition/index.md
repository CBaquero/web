---
layout: paper
title: "The Single-Writer Principle in CRDT Composition"
description: "A generic CRDT composition that turns any sequential data type into a conflict-free replicated one by giving each participant its own single-writer versioned object (a lexicographic pair of version and value), with collections of named sets and flags, e.g. for Doodle-like scheduling."
authors: ["Vitor Enes", "Paulo Sérgio Almeida", "Carlos Baquero"]
venue: "Proceedings of the Programming Models and Languages for Distributed Computing (PMLDC '17)"
venue_type: conference
firstpage: 1
lastpage: 3
year: 2017
pub_date: "2017/06"
publisher: "ACM"
doi: "10.1145/3166089.3168733"
pdf: /pdf/enes2017-single-writer-principle-pmldc-authorversion.pdf
pdf_version: "Author's version (final text, June 2017), posted for personal use with the ACM notice."
keywords: ["single-writer principle", "CRDT composition", "state-based CRDTs", "join-semilattices", "lexicographic product", "versioned objects", "sequential data types", "collaborative applications", "CRDT"]
abstract: |
  Multi-master replication in a distributed system setting allows each node holding a replica to update and query the local replica, and disseminate updates to other nodes. Obtaining high availability typically entails allowing replicas to diverge and requires a background mechanism for re-establishing consistency. Conflict-free Replicated Data Types (CRDTs) extend standard sequential data-types with appropriate merge functions, and often can be composed together to create more complex ones. In this work we add a generic CRDT composition approach that explores the single-writer principle. By carefully controlling which part of the composition can be updated by each replica, we can derive efficient designs that cover new use-cases. After introducing the new construction we exemplify some uses, including how to emulate a simple Doodle functionality for selecting a common meeting schedule among different participants.
bibtex: |
  @inproceedings{EnesAB17,
    author    = {Vitor Enes and Paulo S{\'{e}}rgio Almeida and Carlos Baquero},
    title     = {The Single-Writer Principle in {CRDT} Composition},
    booktitle = {Proceedings of the Programming Models and Languages for Distributed Computing, PMLDC@ECOOP 2017},
    pages     = {1--3},
    publisher = {{ACM}},
    year      = {2017},
    doi       = {10.1145/3166089.3168733}
  }
---

## Summary

In many collaborative applications, each part of a shared object belongs to one participant. In Doodle, for example, each participant edits only their own availability. Existing CRDT designs, such as a map from participants to sets, are unnecessarily complex here: they do not exploit the fact that conflicting updates to each part never occur. This short paper makes the **single-writer principle** an explicit CRDT composition construct.

- **From sequential values to a join-semilattice.** Any set of values of a sequential data type can be "sinked": the values are left unordered (an antichain) and a top element ⊤ is added. Two different values join to ⊤.
- **Single-writer versioned object.** The **lexicographic product** of a version number and a sinked value, ℕ ⊠ S. An update increments the version and applies a sequential operation to the value. With a single writer, equal versions always carry equal values, so ⊤ is never produced in a merge.
- **Collections of named single-writer objects.** A map from participant ids to versioned objects, where only participant *i* updates entry *i*. The join is generic and does not depend on the data type, so **any sequential data type** becomes a CRDT this way. Examples:
  - **named sets**, with *union* and *intersection* queries. Intersection gives the dates on which all Doodle participants are available;
  - **named flags**, with *some* and *all* queries. These can model a task completed by all participants, or by at least one.

The paper notes that the construction already appears hidden inside some CRDT counter designs, and argues that making it explicit gives a safe tool for building complex compositions.

## Cite this paper for

- The **single-writer principle** as an explicit **CRDT composition** construct.
- **Single-writer versioned objects** (lexicographic pairs of version and sinked value), which make any sequential data type replicable without conflicts.
- **Per-participant collections** of CRDTs for collaborative applications such as Doodle-like scheduling.

## Related papers (Carlos Baquero and co-authors)

- [Higher-Order Patterns in Replicated Data Types]({{ '/papers/higher-order-patterns-replicated-data-types/' | relative_url }}). PaPoC 2019, which derives flags, sets and registers from four primitive CRDTs with higher-order denotations (Causal, Lww, Set, Map).
- [Composition in State-based Replicated Data Types]({{ '/papers/composition-state-based-replicated-data-types/' | relative_url }}). Bulletin of the EATCS 2017, on lattice compositions including lexicographic products.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018, whose counters use this pattern implicitly.
- [Join Decompositions for Efficient Synchronization of CRDTs after a Network Partition]({{ '/papers/join-decompositions-crdt-synchronization/' | relative_url }}). PMLDC 2016.
