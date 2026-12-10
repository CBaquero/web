---
layout: paper
title: "Eventually Consistent Register Revisited"
description: "A replicated register that combines causality (to detect concurrent writes, as in the multi-value register) with an application-defined order on values (to resolve them), generalizing both multi-value and last-writer-wins registers, with an optimized state-based implementation."
authors: ["Marek Zawirski", "Carlos Baquero", "Annette Bieniusa", "Nuno Preguiça", "Marc Shapiro"]
venue: "Proceedings of the 2nd Workshop on the Principles and Practice of Consistency for Distributed Data (PaPoC '16)"
venue_type: conference
firstpage: 1
lastpage: 3
year: 2016
pub_date: "2016/04"
publisher: "ACM"
doi: "10.1145/2911151.2911157"
pdf: /pdf/zawirski2016-register-revisited-papoc-authorversion.pdf
pdf_version: "Author's version (camera-ready, April 2016), posted for personal use with the ACM notice."
other_versions:
  - label: "Extended version (8 pages): arXiv:1511.05010"
    url: "https://arxiv.org/abs/1511.05010"
keywords: ["CRDT", "multi-value register", "register", "conflict resolution", "last-writer-wins", "causality", "version vectors", "partial order", "eventual consistency", "replicated data types"]
abstract: |
  In order to converge in the presence of concurrent updates, modern eventually consistent replication systems rely on causality information and operation semantics. It is relatively easy to use semantics of high-level operations on replicated data structures, such as sets, lists, etc. However, it is difficult to exploit semantics of operations on registers, which store opaque data. In existing register designs, concurrent writes are resolved either by the application, or by arbitrating them according to their timestamps. The former is complex and may require user intervention, whereas the latter causes arbitrary updates to be lost. In this work, we identify a register construction that generalizes existing ones by combining runtime causality ordering, to identify concurrent writes, with static data semantics, to resolve them. We propose a simple conflict resolution template based on an application-predefined order on the domain of values. It eliminates or reduces the number of conflicts that need to be resolved by the user or by an explicit application logic. We illustrate some variants of our approach with use cases, and how it generalizes existing designs.
bibtex: |
  @inproceedings{ZawirskiBBPS16,
    author    = {Marek Zawirski and Carlos Baquero and Annette Bieniusa and Nuno Pregui{\c{c}}a and Marc Shapiro},
    title     = {Eventually Consistent Register Revisited},
    booktitle = {Proceedings of the 2nd Workshop on the Principles and Practice of Consistency for Distributed Data, PaPoC@EuroSys 2016},
    pages     = {1--3},
    publisher = {{ACM}},
    year      = {2016},
    doi       = {10.1145/2911151.2911157}
  }
---

## Summary

Registers hold opaque values, so replicated registers have little semantics to resolve concurrent writes. Existing designs either hand all concurrent values to the application, as the **multi-value register** does, or arbitrate by timestamp, as the **last-writer-wins (LWW)** register does. The first pushes conflicts to the application or user. The second silently loses arbitrary updates. This short paper proposes a register that **uses causality to detect concurrent writes and an application-defined order on values to resolve them**.

- **Generalized multi-value register.** The value is *resolve*(*F*<sub>mvr</sub>), where *F*<sub>mvr</sub> returns the causally maximal writes and *resolve* removes some or all of the conflicts.
- **Order-based resolution.** Given a strict **partial order** ≺ on values, *resolve* keeps only the **maximal** concurrent values.
  - An empty order gives the classical multi-value register.
  - A **total order** guarantees at most one value, as a sequential register does.
- **Use cases.**
  - A bug tracker's **priority** register converges to the highest of concurrently assigned levels, but can still be lowered by a later write.
  - A **status** register with a partial order (assigned above open, and two incomparable "closed" states) converges to one value, except when a bug is concurrently closed as fixed and as irreproducible.
  - Ordering by **timestamp** gives LWW-like behaviour, but only among concurrent writes. A write with a far-future timestamp can no longer block later writes that have observed it.
- **Optimized implementation.** A state-based design stores a single scalar clock per value, plus one version vector for the whole register. The classical multi-value register keeps a version vector per value.

The arXiv version (1511.05010) is a longer, 8-page account of the same work.

## Cite this paper for

- A **register CRDT with data-driven conflict resolution**: causality detects concurrent writes, and an **application-defined order** on values resolves them.
- A construction that **generalizes both the multi-value register and the LWW register**, avoiding LWW anomalies caused by clock skew.
- An **optimized multi-value register** that uses one scalar clock per value and a single version vector.

## Use in practice

- **Collabs**: the [Collabs](https://github.com/composablesys/collabs) collaborative-data library implements `CVar` and `CValueMap` as aggregators over multi-value registers. Its [algorithms page](https://github.com/composablesys/collabs/blob/master/docs/src/further_info/algorithms.md) cites this paper for both. By default, the aggregator returns the conflicting value with the least sender id.

## Related papers (Carlos Baquero and co-authors)

- [An Optimized Conflict-free Replicated Set]({{ '/papers/optimized-conflict-free-replicated-set/' | relative_url }}). INRIA RR-8083, 2012, which uses the same scalar-clock-plus-version-vector optimization for sets.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [Dotted Version Vectors]({{ '/papers/dotted-version-vectors/' | relative_url }}). DAIS 2014, on efficient causality tracking for multi-value storage.
