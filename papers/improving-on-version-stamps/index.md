---
layout: paper
title: "Improving on Version Stamps"
description: "Shows that version stamps suffer unbounded growth of their identity namespace under a common pattern of repeated joins and forks between alternating replicas, and sketches Dynamic Map Clocks, a hybrid of version-stamp identity management with counters that avoids this pollution; a step between Version Stamps and Interval Tree Clocks."
authors: ["Paulo Sérgio Almeida", "Carlos Baquero", "Victor Fonte"]
venue: "On the Move to Meaningful Internet Systems 2007: OTM 2007 Workshops"
venue_type: conference
series: "LNCS 4806"
firstpage: 1025
lastpage: 1031
year: 2007
pub_date: "2007/11"
publisher: "Springer"
doi: "10.1007/978-3-540-76890-6_29"
pdf: /pdf/almeida2007-improving-version-stamps-rdds-authorversion.pdf
pdf_version: "Authors' version (July 2007), with the Springer notice. Its 7 pages and abstract match the published paper; we could not confirm that it is the final camera-ready."
keywords: ["version stamps", "version vectors", "causality tracking", "update tracking", "optimistic replication", "decentralized identifiers", "fork and join", "Dynamic Map Clocks", "namespace pollution", "Interval Tree Clocks"]
abstract: |
  Optimistic distributed systems often rely on version vectors or their variants in order to track updates on replicated objects. Some of these mechanisms rely on some form of global configuration or distributed naming protocol in order to assign unique identifiers to each replica. These approaches are incompatible with replica creation under arbitrary partitions, a typical operation mode in mobile or poorly connected environments. Other mechanisms assign unique identifiers relying on statistical correctness. In previous work we have introduced an update tracking mechanism that overcomes these limitations. This paper presents results from recent experimentation, that brought to surface a particular pattern of operation that results in an unforeseen, unlimited growth in space consumption. We also describe informally a new update tracking mechanism that does not exhibit this pathological growth while providing guaranteed unique identifiers for a dynamic number of replicas under arbitrary partitions and the same functionality of version vectors.
bibtex: |
  @inproceedings{AlmeidaBF07,
    author    = {Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Victor Fonte},
    title     = {Improving on Version Stamps},
    booktitle = {On the Move to Meaningful Internet Systems 2007: {OTM} 2007 Workshops},
    series    = {Lecture Notes in Computer Science},
    volume    = {4806},
    pages     = {1025--1031},
    publisher = {Springer},
    year      = {2007},
    doi       = {10.1007/978-3-540-76890-6_29}
  }
---

## Summary

[Version Stamps]({{ '/papers/version-stamps/' | relative_url }}) (ICDCS 2002) track update dependencies **without global identifiers**. Identities are created locally by forking, which splits a binary-string namespace, and merged by joining. This makes them suitable for replicas created under arbitrary partitions. They had been used in the Panasync decentralized file replication system.

This short paper reports what experimentation revealed, and proposes a fix.

- **Namespace pollution.** Create three replicas, then repeatedly join two of them and fork again, alternating which replicas are involved. The identity components become ever more refined and **cannot be simplified** by later joins. Because updates copy the identity into the update component, the growth spreads there too. The mechanism stays correct, but its space use **grows without bound**, and the pattern appears to be common in practice.
- **Dynamic Map Clocks.** A new, informally described mechanism.
  - It keeps version stamps' autonomous identity management, but **reintroduces counters**.
  - The key property is that each replica must always hold at least one identity **exclusive** to it, and it registers an update by incrementing that identity's counter.
  - A fork can either specialize a binary identity (010 into 0100 and 0101) or **partition** a set of identities collected in earlier joins. Identities can also be handed over between replicas.
  - This avoids the pollution pattern, and messages can carry metadata for one-way propagation of dependency information.
- **Status.** The authors report a running implementation, checked against causal histories over long random runs. A formalization was ongoing work.

This line of work led to [Interval Tree Clocks]({{ '/papers/interval-tree-clocks/' | relative_url }}) (OPODIS 2008).

## Cite this paper for

- The **namespace pollution problem** of version stamps: unbounded identity growth under repeated alternating joins and forks.
- **Dynamic Map Clocks**: combining decentralized identity management with counters, an intermediate step between Version Stamps and Interval Tree Clocks.

## Related papers (Carlos Baquero and co-authors)

- [Panasync: Dependency Tracking among File Copies]({{ '/papers/panasync-dependency-tracking-file-copies/' | relative_url }}). ACM SIGOPS EW 2000, the file-replication system that motivated version stamps.
- [Version Stamps — Decentralized Version Vectors]({{ '/papers/version-stamps/' | relative_url }}). ICDCS 2002.
- [Interval Tree Clocks: A Logical Clock for Dynamic Systems]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008.
- [Bounded Version Vectors]({{ '/papers/bounded-version-vectors/' | relative_url }}). DISC 2004.
