---
layout: paper
title: "Interval Tree Clocks: A Logical Clock for Dynamic Systems"
description: "A logical clock that replaces vector clocks and version vectors when processes or replicas are created and retired dynamically, with no global ids."
authors: ["Paulo Sérgio Almeida", "Carlos Baquero", "Victor Fonte"]
venue: "Principles of Distributed Systems (OPODIS 2008)"
venue_type: conference
series: "Lecture Notes in Computer Science, vol. 5401"
firstpage: 259
lastpage: 274
year: 2008
pub_date: "2008/12"
publisher: "Springer"
doi: "10.1007/978-3-540-92221-6_18"
pdf: /pdf/almeida2008-interval-tree-clocks-opodis-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready version, October 2008)."
keywords: ["interval tree clocks", "ITC", "logical clocks", "causality tracking", "vector clocks", "version vectors", "dynamic systems", "decentralized identifiers", "fork-event-join model", "churn", "peer-to-peer", "partial order", "happened-before"]
abstract: |
  Causality tracking mechanisms, such as vector clocks and version vectors, rely on mappings from globally unique identifiers to integer counters. In a system with a well known set of entities these ids can be preconfigured and given distinct positions in a vector or distinct names in a mapping. Id management is more problematic in dynamic systems, with large and highly variable number of entities, being worsened when network partitions occur. Present solutions for causality tracking are not appropriate to these increasingly common scenarios. In this paper we introduce Interval Tree Clocks, a novel causality tracking mechanism that can be used in scenarios with a dynamic number of entities, allowing a completely decentralized creation of processes/replicas without need for global identifiers or global coordination. The mechanism has a variable size representation that adapts automatically to the number of existing entities, growing or shrinking appropriately. The representation is so compact that the mechanism can even be considered for scenarios with a fixed number of entities, which makes it a general substitute for vector clocks and version vectors.
bibtex: |
  @inproceedings{AlmeidaBF08,
    author    = {Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Victor Fonte},
    title     = {Interval Tree Clocks: A Logical Clock for Dynamic Systems},
    booktitle = {Principles of Distributed Systems, 12th International Conference, {OPODIS} 2008},
    series    = {Lecture Notes in Computer Science},
    volume    = {5401},
    pages     = {259--274},
    publisher = {Springer},
    year      = {2008},
    doi       = {10.1007/978-3-540-92221-6_18}
  }
---

## Summary

Vector clocks and version vectors track causality by mapping a **globally unique id** for each process or replica to a counter. That works when the set of participants is fixed and known. It breaks down in **dynamic systems**, such as peer-to-peer networks with churn or systems where replicas are created and retired often. Ids must then be allocated without coordination, and retiring ids normally needs global agreement, which a single unreachable node can block. In practice, vectors either grow without bound or are pruned in unsafe ways.

**Interval Tree Clocks (ITC)** solve this without any global ids or global coordination. The paper first introduces a **fork–event–join model** with three core operations on stamps, each a pair of an *id* and an *event component*:

- **fork** clones a stamp into two with distinct ids;
- **event** records a new event;
- **join** merges two stamps, which also retires an id.

Classic operations are compositions of these: send is event then peek (an anonymous copy), receive is join then event, and replica synchronization is join then fork.

In ITC, a stamp is read as a pair of functions over the real interval **[0, 1)**:

- The **id** is a binary tree describing the set of subintervals that the entity owns. Forking splits the owned intervals between the two new entities, and joining merges them back, so ids are **created, retired and reused locally**.
- The **event component** is a binary tree mapping intervals to integers. Comparison and join are pointwise on these functions. An event inflates the function only over intervals the entity owns, which generalizes incrementing your own entry in a vector.

Normal-form rules keep both trees small, so **stamps grow and shrink with the number of active entities**. The paper includes a compact binary encoding and simulations of dynamic (replica churn) and static (message passing) scenarios. They show that stamp size stabilizes over time, unlike the authors' earlier Version Stamps, so ITC is practical as a general replacement for vector clocks and version vectors.

## Cite this paper for

- **Interval Tree Clocks (ITC)** and causality tracking in **dynamic systems** with process or replica creation and retirement.
- Logical clocks **without globally unique ids**: decentralized id creation, retirement and reuse, with no global coordination or garbage collection.
- The **fork–event–join model** as a kernel for describing logical clocks (vector clocks, version vectors and others).
- A **general substitute for vector clocks and version vectors**, including in static settings.

## Implementations

- [Reference implementations in Java, C and Erlang](https://github.com/ricardobcl/Interval-Tree-Clocks), with a maintained [Erlang fork](https://github.com/ferd/Interval-Tree-Clocks) published on Hex as [`interval_tree_clocks`](https://hex.pm/packages/interval_tree_clocks).
- Independent implementations in other languages, among them Rust ([`itc`](https://docs.rs/itc/latest/itc/)), Haskell ([`interval-tree-clock`](https://hackage.haskell.org/package/interval-tree-clock)), C# ([Itc4net](https://github.com/fallin/Itc4net)), Go ([go-itc](https://github.com/ziglet-io/go-itc)), Scala ([interval-tree-clocks](https://github.com/ckuessner/interval-tree-clocks)) and JavaScript ([itc-js](https://github.com/coldrift/itc-js)).

## Related papers (Carlos Baquero and co-authors)

- [Causality in Autonomous Mobile Systems]({{ '/papers/causality-autonomous-mobile-systems/' | relative_url }}). ERSADS 1999, an early time-stamping scheme for causality with fork (duplication) and join (combination) and no global identities.
- [Improving on Version Stamps]({{ '/papers/improving-on-version-stamps/' | relative_url }}). OTM Workshops 2007, which identifies namespace pollution in version stamps and sketches Dynamic Map Clocks.
- [Version Stamps — Decentralized Version Vectors]({{ '/papers/version-stamps/' | relative_url }}). ICDCS 2002, the predecessor with fork/join identities.
- [Bounded Version Vectors]({{ '/papers/bounded-version-vectors/' | relative_url }}). DISC 2004.
- [Version Stamps: Decentralized Version Vectors](https://doi.org/10.1109/ICDCS.2002.1022304). ICDCS 2002, the authors' earlier mechanism, whose id management inspired ITC.
- [Dotted Version Vectors: Logical Clocks for Optimistic Replication](https://arxiv.org/abs/1011.5808).
- [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}). Communications of the ACM, 2016.
- [Causality is Graphically Simple](https://arxiv.org/abs/2012.09086).

For a history of the ideas behind logical clocks, see the report [The Clock That Ran Away: What Became of Time, Clocks, and the Ordering of Events]({{ '/genealogies/01-time-clocks/' | relative_url }}).
