---
layout: paper
title: "ID Generation in Mobile Environments"
description: "Poster paper at CSMU 2006 (Conference on Mobile and Ubiquitous Systems, Guimarães) on generating unique identifiers for devices in mobile systems. It reviews time-, name- and random-based mechanisms and centralized, non-centralized (UUID) and distributed (Bayou, Panasync) techniques. Fixed-length UUIDs can be too long for small sensors and too short for huge networks; central servers need connectivity that mobile devices lack. Using the birthday problem, it derives the ID length that keeps the probability of no collision (the ID trust) above a target for a given number of entities. It proposes random IDs whose length grows with the system, so the trust stays fixed. That needs an estimate of the system size, to be obtained either through a recursive scheme that tracks known IDs in Bloom filters or through new aggregation algorithms. A short temporary ID covers first contact. The starting point of Paulo Jesus's work on distributed aggregation and size estimation."
authors: ["Paulo Jesus", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "Proceedings of CSMU 2006, Conferência sobre Sistemas Móveis e Ubíquos (Conference on Mobile and Ubiquitous Systems), Guimarães, Portugal, poster session"
venue_type: conference
firstpage: 159
lastpage: 162
year: 2006
pub_date: "2006"
open_copy_url: "https://hdl.handle.net/1822/36065"
open_copy_label: "Open-access copy of the proceedings version in RepositóriUM, the University of Minho repository (not hosted here)."
keywords: ["unique identifiers", "ID generation", "UUID", "mobile computing", "birthday problem", "collision probability", "variable-length identifiers", "network size estimation", "distributed aggregation", "Bloom filters", "disconnected operation"]
abstract: |
  This work is focused in the ID generation problem in mobile environments. We discuss the suitability of traditional mechanisms and techniques to generate IDs in mobile environments. Based on the "Birthday Problem", we deduced some formulas to evaluate the ID trust that is directly related to the number of entities in the system. The estimation of the system size revels to be the main problem of our approach. To deal with it, we develop a recursive schema that needs to be evaluated. Alternatively, we also design an aggregation algorithm to estimate the system size, which results are currently been analyzed.
bibtex: |
  @inproceedings{Jesus06IDGeneration,
    author    = {Paulo Jesus and Carlos Baquero and Paulo S{\'e}rgio Almeida},
    title     = {{ID} Generation in Mobile Environments},
    booktitle = {Proceedings of CSMU 2006, Confer{\^e}ncia sobre Sistemas M{\'o}veis e Ub{\'\i}quos},
    address   = {Guimar{\~a}es, Portugal},
    pages     = {159--162},
    year      = {2006}
  }
---

## Summary

When devices join and leave a mobile system at any time, a new device often needs an identifier that is unique system-wide before it can interact. This poster paper asks which **ID generation** techniques suit mobile environments and proposes one whose collision risk stays fixed as the system grows.

- **Existing techniques.** Mechanisms are time-based, name-based or random-based. Techniques are:
  - **centralized**, as in license-key registration, which guarantees uniqueness but needs a connection to the central entity, often unavailable to mobile devices;
  - **non-centralized**, like the **UUID** standard, which works while disconnected, but whose fixed length can be too long for memory-poor sensors and too short for huge "dust networks";
  - **distributed**, as in **Bayou** and **Panasync**, where new IDs are derived from any reachable server, so one connection to any member is enough.
- **Collision analysis.** Random IDs aren't collision-safe; UUIDs simply assume the risk is negligible. From the **birthday problem**, the paper derives formulas for the **ID trust**, the probability that no two IDs collide:
  - the trust for a given number of entities and ID space;
  - how many entities an ID space supports at a minimum trust;
  - the minimum ID length in bits for n entities at trust P, roughly log2(n(n−1) / (2 ln(1/P))).
- **Approach.** New random IDs get a **length that grows with the population**, so IDs of different sizes coexist and the trust stays fixed.
  - The hard part is **estimating the system size**. Existing aggregation protocols aren't adapted to mobile settings.
  - Two options are under study: a recursive scheme that tracks known IDs compactly in **Bloom filters**, and new **aggregation algorithms** for size estimation.
  - A device first uses a **temporary random ID** of conservative length for local contact, then takes a permanent one sized from the estimate, without polluting the ID space.

## Cite this paper for

- **Sizing random identifiers from the birthday bound**: the minimum ID length for a target probability of no collision among n entities.
- **Variable-length IDs that keep a fixed collision risk** as a mobile system grows, instead of fixed-length UUIDs.
- **Network size estimation as the enabler of ID generation** in nearly anonymous mobile systems, motivating distributed aggregation.

## Related papers (Carlos Baquero and co-authors)

- [A Study on Aggregation by Averaging Algorithms]({{ '/papers/study-aggregation-averaging-algorithms/' | relative_url }}). EuroSys 2007 poster, the authors' next step on the aggregation algorithms this paper calls for.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE Communications Surveys & Tutorials, Paulo Jesus's later survey of aggregation and size estimation.
- [Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes]({{ '/papers/extrema-propagation/' | relative_url }}). IEEE TPDS, a network size estimator that works in anonymous settings.
- [Panasync: Dependency Tracking among File Copies]({{ '/papers/panasync-dependency-tracking-file-copies/' | relative_url }}). ACM SIGOPS European Workshop 2000, cited here for its distributed ID creation.
- [FEW: File Management for Portable Devices]({{ '/papers/few-file-management-portable-devices/' | relative_url }}). IWSSPS 2005, cited here as a system that must identify each unit of replication.
- [Scalable Bloom Filters]({{ '/papers/scalable-bloom-filters/' | relative_url }}). Information Processing Letters 2007, on Bloom filters that grow with the set, a structure this paper considers for tracking known IDs.
