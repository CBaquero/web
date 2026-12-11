---
layout: paper
title: "Higher-Order Patterns in Replicated Data Types"
description: "Gives CRDTs denotational definitions as functions from the set of known events to a value, and factors out higher-order patterns. Causal(C) and Lww(C) restrict events to the maximal ones under causality or timestamps. Set(C) builds a set from a flag that votes on each element's presence, and Map and mapo restructure denotations. From four primitives (enable-once flag, disable-once flag, PNCounter and LWWRegister), it derives the enable-wins and disable-wins flags, all known sets (GSet, 2PSet, AWSet, RWSet, LWW variants), the multi-value register and the Redis register."
authors: ["Adriaan Leijnse", "Paulo Sérgio Almeida", "Carlos Baquero"]
venue: "Proceedings of the 6th Workshop on Principles and Practice of Consistency for Distributed Data (PaPoC '19)"
venue_type: conference
firstpage: 1
lastpage: 6
year: 2019
pub_date: "2019/03/25"
publisher: "ACM"
doi: "10.1145/3301419.3323971"
pdf: /pdf/leijnse2019-higher-order-patterns-papoc-authorversion.pdf
pdf_version: "Authors' version (camera-ready), posted for personal use with the ACM notice."
other_versions:
  - label: "Submitted version in the INESC TEC repository (February 2019), an earlier version"
    url: "https://repositorio.inesctec.pt/handle/123456789/10536"
keywords: ["CRDTs", "conflict-free replicated data types", "denotational semantics", "higher-order denotations", "flags", "sets", "registers", "multi-value register", "last-writer-wins", "causality", "composition"]
abstract: |
  The design of Conflict-free Replicated Data Types traditionally requires implementing new designs from scratch to meet a desired behavior. Although there are composition rules that can guide the process, there has not been a lot of work explaining how existing data types relate to each other, nor work that factors out common patterns. To bring clarity to the field we explain underlying patterns that are common to flags, sets, and registers. The identified patterns are succinct and composable, which gives them the power to explain both current designs and open up the space for new ones.
bibtex: |
  @inproceedings{LeijnseAB19,
    author    = {Adriaan Leijnse and Paulo S{\'{e}}rgio Almeida and Carlos Baquero},
    title     = {Higher-Order Patterns in Replicated Data Types},
    booktitle = {Proceedings of the 6th Workshop on Principles and Practice of Consistency for Distributed Data, PaPoC@EuroSys 2019},
    pages     = {1--6},
    publisher = {{ACM}},
    year      = {2019},
    doi       = {10.1145/3301419.3323971}
  }
---

## Summary

Why do the add-wins set and the enable-wins flag have such similar definitions, and can one be defined in terms of the other? The paper shows that it can. Many CRDTs usually treated as primitive share **semantic patterns** that can be factored out, instead of designing and implementing each CRDT from scratch.

- **Denotational view.** A CRDT is a **denotation**: a function from the set of events a replica knows to the CRDT's value. Each event has a unique id, an operation, a wall-clock timestamp, and the set of events it knows of, which gives causality.
- **Higher-order denotations** are functions from denotations to denotations.
  - max<,∗(C) applies C only to the **maximal events** under an ordering on some property of the events.
    - **Causal(C)** keeps the events that are maximal under causality, that is, the concurrent ones.
    - **Lww(C)** keeps the events with the highest timestamp.
  - **Set(C)** turns a flag C into a set: each element's adds and removes act as enable and disable "votes" on its presence.
  - **Map(C)** groups operations by key, **mapo** transforms operations, and function composition transforms values.
- **New primitive flags.** The **enable-once** and **disable-once** flags (EOFlag, DOFlag) allow a single activation or deactivation.
  - The enable-wins and disable-wins flags are Causal(EOFlag) and Causal(DOFlag). Their last-writer-wins variants are Lww(EOFlag) and Lww(DOFlag).
- **Catalogue of derived types.** From just **EOFlag, DOFlag, PNCounter and LWWRegister**:
  - **every set in the literature** is Set(C) of some flag: GSet, 2PSet, PNSet, LWWSet, AWSet, RWSet, LWWAWSet and LWWRWSet;
  - PNFlag and LWWFlag come from the counter and the register by transforming operations and values;
  - the **multi-value register** is Causal(GSet), with writes mapped to adds;
  - the **Redis register** is Causal(LWWRegister): last writer wins only among concurrent writes.
- **Relation to earlier work.** The authors compare this with Gotsman and Yang's composite data types, Burckhardt et al.'s specification framework, and Gadducci et al.'s denotational semantics. What is new here is finding structure inside types normally treated as primitive.
- **Future work.** The authors plan to use these patterns as a definition language that can be compiled to efficient state-based or operation-based implementations.

## Cite this paper for

- **Higher-order denotations for CRDTs**: Causal, Lww, Set and Map, which factor out common patterns of flags, sets and registers.
- **Deriving the standard CRDTs from four primitives** (enable-once flag, disable-once flag, PNCounter, LWWRegister), including all set variants, the multi-value register as Causal(GSet), and the Redis register as Causal(LWWRegister).
- **The enable-once and disable-once flags** as primitive building blocks.

## Related papers (Carlos Baquero and co-authors)

- [Composition in State-based Replicated Data Types]({{ '/papers/composition-state-based-replicated-data-types/' | relative_url }}). Bulletin of the EATCS 2017, on composing CRDTs at the level of lattices.
- [The Single-Writer Principle in CRDT Composition]({{ '/papers/single-writer-principle-crdt-composition/' | relative_url }}). PMLDC 2017, another approach to composing CRDTs.
- [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). DAIS 2014, which defines CRDTs as functions over a partially ordered log of operations, a closely related view.
- [Integration Challenges of Pure Operation-based CRDTs in Redis]({{ '/papers/pure-op-based-crdts-redis/' | relative_url }}). PMLDC 2016, on CRDTs in Redis.
