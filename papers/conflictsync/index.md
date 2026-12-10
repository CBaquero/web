---
layout: paper
title: "ConflictSync: Bandwidth Efficient Synchronization of Divergent State"
description: "ConflictSync synchronizes state-based CRDTs by treating synchronization as set reconciliation over irredundant join decompositions: Bloom-filter prefiltering followed by rateless IBLT reconciliation of hashes of join-irreducible states. It guarantees convergence, needs no per-peer metadata, and cuts total data transfer by up to 18× compared with full-state exchange."
authors: ["Pedro Silva Gomes", "Miguel Boaventura Rodrigues", "Carlos Baquero"]
venue: "Proceedings of the 13th International Workshop on Principles and Practice of Consistency for Distributed Data (PaPoC 2026)"
venue_type: conference
firstpage: 32
lastpage: 39
year: 2026
pub_date: "2026/04/26"
publisher: "ACM"
doi: "10.1145/3806077.3806697"
pdf: /pdf/gomes2026-conflictsync-papoc-ccby.pdf
pdf_version: "Authors' camera-ready version (April 2026), published open access under a Creative Commons Attribution 4.0 International licence (CC BY 4.0). Page numbers start at 1 rather than 32."
other_versions:
  - label: "arXiv:2505.01144 (earlier preprint, 2025)"
    url: "https://arxiv.org/abs/2505.01144"
keywords: ["CRDT", "state-based CRDTs", "synchronization", "anti-entropy", "set reconciliation", "rateless IBLT", "Bloom filters", "join decompositions", "bandwidth efficiency", "digest-driven synchronization"]
abstract: |
  State-based Conflict-Free Replicated Data Types (CRDTs) are widely used in distributed systems to ensure high availability without coordination. However, their naive synchronization strategy, transmitting the full state, incurs high communication costs. In this paper, we: (1) propose ConflictSync, a digest-driven synchronization algorithm, which reduces total data transfer by up to 18× compared to full-state transmissions; (2) formulate state-based CRDT synchronization as set reconciliation over irredundant join decompositions; (3) generalize Rateless Set Reconciliation for variable-sized elements, at the cost of an additional communication step; (4) introduce a new generic set reconciliation solution, integrating Bloom Filters with rateless IBLTs; (5) experimentally evaluate the novel synchronization strategies.
bibtex: |
  @inproceedings{GomesRB26,
    author    = {Pedro Silva Gomes and Miguel Boaventura Rodrigues and Carlos Baquero},
    title     = {{ConflictSync}: Bandwidth Efficient Synchronization of Divergent State},
    booktitle = {Proceedings of the 13th International Workshop on Principles and Practice of Consistency for Distributed Data, PaPoC 2026},
    pages     = {32--39},
    publisher = {{ACM}},
    year      = {2026},
    doi       = {10.1145/3806077.3806697}
  }
---

## Summary

State-based CRDTs usually synchronize by sending the **full state**, which is wasteful when replicas are nearly identical. Delta-based approaches keep per-peer metadata that can grow without bound, and they fall back to full-state transfer when that metadata is garbage-collected. Merkle-tree approaches need round trips proportional to tree depth.

**ConflictSync** is a **digest-driven** synchronization protocol for any state-based CRDT that has an irredundant join decomposition.

- **Synchronization as set reconciliation.** A CRDT state decomposes into its join-irreducible components, so synchronizing two replicas means reconciling those two sets. Each replica then sends only the components its peer is missing.
- **Variable-sized elements.** Rateless set reconciliation assumes fixed-size elements. ConflictSync reconciles fixed-length **cryptographic hashes** of the components, then exchanges the missing components, at the cost of one extra step.
- **Algorithms compared.**
  - **Bucketing:** hash-partitioned buckets with per-bucket digests.
  - **Bloom + Bucketing.**
  - **Rateless** reconciliation, using rateless IBLTs.
  - **Bloom + Rateless**, the algorithm of choice. A Bloom filter first removes elements that are definitely missing, then rateless IBLTs fix the remaining false positives. Unlike Graphene, which uses fixed-size IBLTs whose decoding can fail, rateless reconciliation keeps streaming symbols until it decodes, so convergence is **guaranteed**.
- **Evaluation.** Pairs of replicas with controlled Jaccard similarity over random variable-sized strings. Bloom + Rateless with a 1% false-positive rate performs best over the widest range of similarities. Extra Bloom-filter precision quickly stops paying off. Total transfer drops by **up to 18×** compared with full-state synchronization.
- **Future work:** adaptive tuning of Bloom filter parameters, richer CRDTs such as nested maps, and multi-party anti-entropy.

## Implementations

- [pedrogomes29/conflict-sync](https://github.com/pedrogomes29/conflict-sync): the authors' Rust implementation and evaluation, MIT licence. It covers G-Sets, AW-Sets and PN-Counters, and the paper points to it for reproducing all experiments.

## Cite this paper for

- **State-based CRDT synchronization as set reconciliation over irredundant join decompositions.**
- **Rateless set reconciliation for variable-sized elements** (reconciling hashes, then exchanging components).
- Combining **Bloom filters with rateless IBLTs** for convergent, bandwidth-efficient set reconciliation.

## Related papers (Carlos Baquero and co-authors)

- [Rateless Bloom Filters: Set Reconciliation for Divergent Replicas with Variable-Sized Elements]({{ '/papers/rateless-bloom-filters/' | relative_url }}). arXiv 2025, a follow-up with self-sizing Bloom filters for reconciliation.
- [Efficient Synchronization of State-based CRDTs]({{ '/papers/efficient-synchronization-state-based-crdts/' | relative_url }}). ICDE 2019.
- [Join Decompositions for Efficient Synchronization of CRDTs after a Network Partition]({{ '/papers/join-decompositions-crdt-synchronization/' | relative_url }}). PMLDC 2016.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018.
