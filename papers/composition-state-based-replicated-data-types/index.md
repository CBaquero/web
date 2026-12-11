---
layout: paper
title: "Composition in State-based Replicated Data Types"
description: "A survey of the lattice constructions behind state-based CRDTs: primitive lattices, products, lexicographic products, linear sums, maps, sets and maximal elements, together with inflations as mutators, used to derive counters, flags, sets and registers by composition."
authors: ["Carlos Baquero", "Paulo Sérgio Almeida", "Alcino Cunha", "Carla Ferreira"]
venue: "Bulletin of the EATCS (The Distributed Computing Column)"
venue_type: journal
issue: 123
year: 2017
pub_date: "2017/10/12"
publisher: "European Association for Theoretical Computer Science"
publisher_url: "https://bulletin.eatcs.org/index.php/beatcs/article/view/507"
pdf: /pdf/baquero2017-composition-state-based-rdts-beatcs.pdf
pdf_version: "Published version from the Bulletin of the EATCS (authors retain copyright; licensed under a Creative Commons Attribution license)."
keywords: ["CRDT", "state-based CRDTs", "lattices", "join-semilattice", "lattice composition", "inflations", "lexicographic product", "linear sum", "maximal elements", "order theory", "counters", "enable-wins flag", "add-wins set", "multi-value register", "eventual consistency"]
abstract: |
  Keeping replicated data strongly consistent is convenient when communication is fast and available. In internet-scale distributed systems the reality of high communication latencies and likelihood of partitions, leads developers to adopt more relaxed consistency models, such as eventual consistency. Conflict-free Replicated Data Types, bring structure to the design of eventually consistent data management solutions, by precisely describing the behaviour under concurrent updates and guarantying a path to reconciliation. This paper offers a survey of the mathematical structures that support state based multi-master replication with reconciliation, and shows how state structures and state transformations can be composed to provide data types that are now used in practice in many geo-replicated systems.
bibtex: |
  @article{BaqueroACF17,
    author  = {Carlos Baquero and Paulo S{\'{e}}rgio Almeida and Alcino Cunha and Carla Ferreira},
    title   = {Composition in State-based Replicated Data Types},
    journal = {Bulletin of the {EATCS}},
    number  = {123},
    year    = {2017},
    url     = {https://bulletin.eatcs.org/index.php/beatcs/article/view/507}
  }
---

## Summary

A **state-based CRDT** is a lattice of states, merged with a join, plus mutators that may only move the state upwards. This survey, published in the Bulletin's Distributed Computing Column, shows how such datatypes can be **built by composition** from a small set of order-theoretic constructions instead of being designed one at a time.

- **From sets to lattices.** Partial orders, join-semilattices and bottom elements, with **primitive lattices** such as the singleton, booleans (False ⊑ True) and naturals with max.
- **Inflations make CRDTs.** Mutators must be **inflations**, *x* ⊑ *f*(*x*). The paper stresses that this is not the same as monotonicity: for example *f*(*x*) = 2*x* is monotonic but not an inflation. Because states only inflate, joining with an old or duplicated state is harmless, so states can be sent **at least once, in any order**. It distinguishes non-strict and strict inflations, gives primitive inflations (*id*, *True*, *succ*), and states the rules for composing them sequentially.
- **Lattice compositions**, each with its typing rules: **product**, **lexicographic product**, **linear sum**, **functions and maps**, **sets and multisets**, and **maximal elements** (antichains).
- **An abridged catalogue** derived from these constructions:
  - positive counters and positive-negative counters;
  - **enable-wins** and **disable-wins flags**, the enable-wins flag being the flag datatype in Riak;
  - **add-wins** and **remove-wins sets**;
  - a **multi-value register**.

Most of the lattice constructions are standard order theory. The contribution is applying them systematically to the specification of CRDTs. The catalogue illustrates the approach and does not aim for optimized designs. The paper points to the delta-state CRDT work and to Burckhardt et al. (POPL 2014) for efficient implementations and optimality results.

## Cite this paper for

- **Composing state-based CRDTs** from lattice constructions: product, lexicographic product, linear sum, maps, sets and maximal elements.
- The role of **inflations** (as opposed to monotonic functions) as the mutators of state-based CRDTs, and why they make **at-least-once, out-of-order state delivery** safe.
- **Compact lattice-based specifications** of counters, enable-wins and disable-wins flags, add-wins and remove-wins sets, and multi-value registers.

## Related papers (Carlos Baquero and co-authors)

- [Higher-Order Patterns in Replicated Data Types]({{ '/papers/higher-order-patterns-replicated-data-types/' | relative_url }}). PaPoC 2019, which derives flags, sets and registers from four primitive CRDTs with higher-order denotations (Causal, Lww, Set, Map).
- [Using Structural Characteristics for Autonomous Operation]({{ '/papers/structural-characteristics-autonomous-operation/' | relative_url }}). ACM OSR 1999, with convergent merge components for autonomous mobile replicas, a CRDT precursor.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018.
- [The Single-Writer Principle in CRDT Composition]({{ '/papers/single-writer-principle-crdt-composition/' | relative_url }}). PMLDC 2017, a composition built on lexicographic products.
- [Efficient Synchronization of State-based CRDTs]({{ '/papers/efficient-synchronization-state-based-crdts/' | relative_url }}). ICDE 2019.
- [Conflict-Free Replicated Data Types (CRDTs), Encyclopedia of Big Data Technologies]({{ '/papers/crdts-encyclopedia-entry/' | relative_url }}). 2019.
