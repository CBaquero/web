---
layout: paper
title: "Conflict-Free Replicated Data Types (CRDTs)"
description: "Encyclopedia entry giving a concise reference overview of CRDTs: definition, concurrency semantics (registers, counters, sets), state- and operation-based synchronization, key findings, limitations, applications and open research directions."
authors: ["Nuno Preguiça", "Carlos Baquero", "Marc Shapiro"]
venue: "Encyclopedia of Big Data Technologies (S. Sakr, A. Y. Zomaya, eds.)"
venue_type: conference
firstpage: 491
lastpage: 500
year: 2019
pub_date: "2019"
publisher: "Springer"
doi: "10.1007/978-3-319-77525-8_185"
open_copy_url: "https://inria.hal.science/hal-01793586"
open_copy_label: "Authors' version deposited on HAL by Marc Shapiro (May 2018), hal-01793586."
other_versions:
  - label: "First online version (2018): DOI 10.1007/978-3-319-63962-8_185-1"
    url: "https://doi.org/10.1007/978-3-319-63962-8_185-1"
  - label: "Revised online version (2022): DOI 10.1007/978-3-319-63962-8_185-2"
    url: "https://doi.org/10.1007/978-3-319-63962-8_185-2"
  - label: "Related longer overview by Nuno Preguiça: Conflict-free Replicated Data Types: An Overview (arXiv:1806.10254)"
    url: "https://arxiv.org/abs/1806.10254"
keywords: ["CRDT", "conflict-free replicated data types", "eventual consistency", "strong eventual consistency", "concurrency semantics", "add-wins set", "observed-remove set", "multi-value register", "last-writer-wins", "counters", "state-based replication", "operation-based replication", "delta-state CRDTs", "geo-replication", "encyclopedia"]
abstract_heading: "Definition (from the entry)"
abstract: |
  A conflict-free replicated data type (CRDT) is an abstract data type, with a well defined interface, designed to be replicated at multiple processes and exhibiting the following properties: (1) any replica can be modified without coordinating with another replicas; (2) when any two replicas have received the same set of updates, they reach the same state, deterministically, by adopting mathematically sound rules to guarantee state convergence.
bibtex: |
  @incollection{PreguicaBS19,
    author    = {Nuno Pregui{\c{c}}a and Carlos Baquero and Marc Shapiro},
    title     = {Conflict-Free Replicated Data Types {(CRDTs)}},
    booktitle = {Encyclopedia of Big Data Technologies},
    editor    = {Sherif Sakr and Albert Y. Zomaya},
    pages     = {491--500},
    publisher = {Springer},
    year      = {2019},
    doi       = {10.1007/978-3-319-77525-8_185}
  }
---

## Summary

This is a short reference entry on **CRDTs**. It is meant as an entry point to the field for readers who need the main concepts, not as a research paper. It covers:

- **Definition and the two concerns of a CRDT.** Application developers reason about a CRDT's **concurrency semantics**: the object's state for any set of received updates. System developers must provide the **synchronization model** that CRDTs need to work correctly.
- **Concurrency semantics with the happens-before relation**, with formal definitions for:
  - the **add-wins (observed-remove) set** and remove-wins sets;
  - **multi-value** versus **last-writer-wins** registers;
  - **counters**, including a write-wins counter that also supports assignment.

  It also points to CRDTs for lists and sequences, maps, graphs and JSON documents.
- **Synchronization models.**
  - **State-based** replication merges states with a join over a semilattice, and converges when updates are inflations.
  - **Operation-based** replication uses generator and effector functions with reliable, usually causal, delivery.
  - Alternative models include delta-state CRDTs, digest-driven synchronization, compression of operation logs, and pure operation-based CRDTs.
- **Key research findings**:
  - **Sequential semantics should be preserved.** For example, the 2P-Set's inability to re-add an element breaks it, while later add-wins and remove-wins sets preserve it.
  - How designs extend sequential behaviour under concurrency through arbitration.
  - Guarantees and limitations: always-available updates and session guarantees. Some operations, such as closing an auction, still need global agreement, while some invariants can be kept without it using escrow techniques such as the Bounded Counter.
- **Applications.** Storage systems that offer CRDTs as their data model, such as Riak, Redis and Akka, research prototypes, and applications that embed CRDTs.
- **Open research directions**: scalability of causality metadata, reversible computation (undo), security, and verification.

## Cite this paper for

- A **concise, citable reference definition of CRDTs** and their two synchronization models (state-based and operation-based).
- **Concurrency semantics** of common CRDTs (add-wins and remove-wins sets, multi-value and LWW registers, counters) expressed with happens-before.
- An overview of **open problems in CRDT research**: metadata scalability, undo and reversibility, security, and verification.

## Related papers (Carlos Baquero and co-authors)

- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011, the paper that defined CRDTs (its page lists systems that use them).
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018.
- [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). DAIS 2014.
- [An Optimized Conflict-free Replicated Set]({{ '/papers/optimized-conflict-free-replicated-set/' | relative_url }}). INRIA RR-8083, 2012.
