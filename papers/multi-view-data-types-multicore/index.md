---
layout: paper
title: "Multi-view Data Types for Scalable Concurrency in the Multi-core Era"
description: "One-page talk abstract (PMLDC 2017). Synchronization costs limit speedup on many-core machines. CRDTs capture data types with clear concurrency semantics, but their merges are too costly to move directly to shared memory. The talk proposes multi-view data types based on a global-local view model: operations run on a fast local state without synchronization and sync with the shared state only when needed, trading linearizability for scalability. The full design and evaluation are in the Euro-Par 2018 paper Global-Local View."
authors: ["Deepthi Akkoorath", "José Brandão", "Annette Bieniusa", "Carlos Baquero"]
venue: "Proceedings of the Programming Models and Languages for Distributed Computing (PMLDC '17)"
venue_type: conference
year: 2017
pub_date: "2017/06/20"
publisher: "ACM"
doi: "10.1145/3166089.3168448"
pdf: /pdf/akkoorath2017-multi-view-data-types-pmldc-authorversion.pdf
pdf_version: "Authors' version (talk abstract, July 2017), posted for personal use with the ACM notice. Rebuilt from the authors' LaTeX source with the bibliography resolved."
keywords: ["multi-view data types", "global-local view", "shared memory", "multi-core", "CRDTs", "linearizability", "scalability", "concurrent data types"]
abstract: |
  With the rapid growth of number of cores, together with the heterogeneous access latencies, the cost of synchronization and communication between distant components keeps growing. As more general purpose programs exploit the many-core architectures, the speedup achieved will then be limited by the synchronization needed to access shared objects. When building Internet-scale systems, similar concerns lead to the design of scalable systems that limit global synchronization and operate locally when possible. CRDTs succeed in capturing data types with clear concurrency semantics and are now common components in Internet-scale systems. However, they do not migrate trivially to shared-memory architectures due to high computational costs from merge functions, which becomes apparent once network communication is removed.

  In this talk, we discuss multi-view data types for shared-memory architectures, that leverages a global-local view model that distinguishes between a local fast state and a distant shared state. By executing operations on the local state without synchronization, while only synchronizing with the shared state when needed, applications can achieve better scalability at the expense of linearizability - the default correctness criteria for concurrent objects.
bibtex: |
  @inproceedings{AkkoorathBBB17,
    author    = {Deepthi Devaki Akkoorath and Jos{\'{e}} Brand{\~{a}}o and Annette Bieniusa and Carlos Baquero},
    title     = {Multi-view data types for scalable concurrency in the multi-core era},
    booktitle = {Proceedings of the Programming Models and Languages for Distributed Computing, PMLDC@ECOOP 2017},
    pages     = {1},
    publisher = {{ACM}},
    year      = {2017},
    doi       = {10.1145/3166089.3168448}
  }
---

## Summary

This one-page **talk abstract** introduces the idea that the Euro-Par 2018 paper *Global-Local View* develops in full.

- **Problem.** On many-core machines with uneven access latencies, the cost of synchronizing access to shared objects limits speedup.
- **Lesson from Internet-scale systems.** These systems limit global synchronization and operate locally where possible. CRDTs give data types clear concurrency semantics for this setting. They do not carry over directly to shared memory, though: once network costs disappear, the computational cost of their merge functions dominates.
- **Multi-view data types.** A **global-local view** model separates a fast **local state** from a distant **shared state**. Operations run locally without synchronization and synchronize with the shared state only when needed, gaining scalability at the expense of **linearizability**, the usual correctness criterion for concurrent objects.

## Cite this paper for

- **The first presentation of multi-view data types** and the global-local view model for shared-memory concurrency; cite the Euro-Par 2018 paper for the full model and evaluation.
- **Why CRDTs do not transfer directly to multi-core**: merge cost dominates once communication is removed.

## Related papers (Carlos Baquero and co-authors)

- [Global-Local View: Scalable Consistency for Concurrent Data Types]({{ '/papers/global-local-view-concurrent-data-types/' | relative_url }}). Euro-Par 2018, the full paper with mergeable and hybrid data types and their evaluation.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011, the CRDT model referred to in the abstract.
