---
layout: paper
title: "Version Stamps — Decentralized Version Vectors"
description: "Version stamps track update dependencies among replicas without global identifiers or integer counters: identities are built by forking (appending 0/1 to binary strings) and merging on joins, so replicas can be created under arbitrary partitions; the predecessor of Interval Tree Clocks."
authors: ["Paulo Sérgio Almeida", "Carlos Baquero", "Victor Fonte"]
venue: "Proceedings 22nd International Conference on Distributed Computing Systems (ICDCS 2002)"
venue_type: conference
firstpage: 544
lastpage: 551
year: 2002
pub_date: "2002/07"
publisher: "IEEE"
doi: "10.1109/ICDCS.2002.1022304"
pdf: /pdf/almeida2002-version-stamps-icdcs-accepted.pdf
pdf_version: "Authors' final version (the copy formerly posted on Carlos Baquero's university homepage; its text matches the published paper), with the IEEE notice."
keywords: ["version stamps", "version vectors", "causality tracking", "update tracking", "optimistic replication", "decentralized identifiers", "partitioned operation", "mobile computing", "fork and join", "causal histories"]
abstract: |
  Version vectors and their variants play a central role in update tracking in optimistic distributed systems. Existing mechanisms for a variable number of participants use a mapping from identities to integers, and rely on some form of global configuration or distributed naming protocol to assign unique identifiers to each participant. These approaches are incompatible with replica creation under arbitrary partitions, a typical mode of operation in mobile or poorly connected environments. We present an update tracking mechanism that overcomes this limitation; it departs from the traditional mapping and avoids the use of integer counters, while providing all the functionality of version vectors in what concerns version tracking.
bibtex: |
  @inproceedings{AlmeidaBF02,
    author    = {Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Victor Fonte},
    title     = {Version Stamps - Decentralized Version Vectors},
    booktitle = {Proceedings of the 22nd International Conference on Distributed Computing Systems ({ICDCS} 2002)},
    pages     = {544--551},
    publisher = {{IEEE} Computer Society},
    year      = {2002},
    doi       = {10.1109/ICDCS.2002.1022304}
  }
---

## Summary

Version vectors and vector clocks map **unique replica identifiers** to integer counters. Getting unique identifiers requires a server or a distributed naming protocol, which is impossible when replicas are created **under partition**. That is common in mobile and ad hoc settings. Random identifiers only give probabilistic uniqueness.

This paper introduces **version stamps**, which give the version-tracking functionality of version vectors **without global identifiers and without integer counters**.

- **Frontier ordering.** The paper distinguishes comparing elements that **coexist** (a "frontier", which is what version vectors are for) from ordering any two events of a run (what vector clocks do). This clarifies the role of version vectors.
- **Causal histories for dynamic settings.** A model in which replicas evolve by **update**, **fork**, which creates a new replica, and **join**, which merges two.
- **The stamp.** Each version stamp is a pair [update \| id], with each component a set of binary strings.
  - **Fork** appends 0 or 1 to the parent's id, so new identities are created locally and are guaranteed unique among coexisting replicas.
  - **Join** merges the ids and the update components.
  - **Update** records the current id in the update component.
  - Stamps can be **simplified after joins**, because fewer coexisting elements need shorter identities.
- **Correctness.** The paper proves that comparing version stamps gives the same relation between coexisting elements as comparing their causal histories.
- The paper reports a C++ implementation of version stamps for file replication in the PANASYNC project (see [Panasync]({{ '/papers/panasync-dependency-tracking-file-copies/' | relative_url }})).

Version stamps are the precursor of [Interval Tree Clocks]({{ '/papers/interval-tree-clocks/' | relative_url }}) (OPODIS 2008), which extend the fork–event–join idea into a general logical clock.

## Cite this paper for

- **Version stamps**: decentralized version vectors that need no global identifiers or counters, for replicas created under arbitrary partitions.
- The **fork/join model of causality** with identities built locally from binary strings, the basis of Interval Tree Clocks.
- Distinguishing **frontier ordering** (version vectors) from **global event ordering** (vector clocks).

## Related papers (Carlos Baquero and co-authors)

- [Towards Efficient Time-stamping for Autonomous Versioning]({{ '/papers/time-stamping-autonomous-versioning/' | relative_url }}). EPCM'99, with Paulo Sérgio Almeida, an early sketch of decentralized versioning in which forks and joins refine and sum boolean expressions that simplify on convergence.
- [FEW: File Management for Portable Devices]({{ '/papers/few-file-management-portable-devices/' | relative_url }}). IWSSPS 2005, with Nuno Preguiça and others, a replicated file system design for portable storage that relies on autonomous version tracking such as version stamps.
- [Panasync: Dependency Tracking among File Copies]({{ '/papers/panasync-dependency-tracking-file-copies/' | relative_url }}). ACM SIGOPS EW 2000, the file-replication system that motivated version stamps.
- [Causality in Autonomous Mobile Systems]({{ '/papers/causality-autonomous-mobile-systems/' | relative_url }}). ERSADS 1999, an early time-stamping scheme for causality with fork (duplication) and join (combination) and no global identities.
- [Improving on Version Stamps]({{ '/papers/improving-on-version-stamps/' | relative_url }}). OTM Workshops 2007, which identifies namespace pollution in version stamps and sketches Dynamic Map Clocks.
- [Interval Tree Clocks: A Logical Clock for Dynamic Systems]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008.
- [Bounded Version Vectors]({{ '/papers/bounded-version-vectors/' | relative_url }}). DISC 2004.
- [Dotted Version Vectors]({{ '/papers/dotted-version-vectors/' | relative_url }}). DAIS 2014.
- [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}). Communications of the ACM, 2016.
