---
layout: paper
title: "Rateless Bloom Filters: Set Reconciliation for Divergent Replicas with Variable-Sized Elements"
description: "Rateless Bloom Filters stream one-hash Bloom filter slices until a Mullin-style cost model says to stop, matching an optimally sized static filter without knowing the set difference. Combined with rateless IBLTs, the resulting hybrid set reconciliation sends over 20% less data than PinSketch for Jaccard similarity below 85%."
authors: ["Pedro Silva Gomes", "Carlos Baquero"]
venue: "arXiv:2510.27614 [cs.DS]"
venue_type: preprint
year: 2025
pub_date: "2025/10/31"
publisher: "arXiv"
doi: "10.48550/arXiv.2510.27614"
pdf: /pdf/gomes2025-rateless-bloom-filters-arxiv.pdf
pdf_version: "Authors' preprint (arXiv v1, 31 October 2025; under submission)."
other_versions:
  - label: "arXiv abstract page: arXiv:2510.27614"
    url: "https://arxiv.org/abs/2510.27614"
  - label: "SSRN preprint record (doi:10.2139/ssrn.7150954)"
    url: "https://doi.org/10.2139/ssrn.7150954"
keywords: ["set reconciliation", "Bloom filters", "rateless Bloom filter", "rateless IBLT", "invertible Bloom lookup tables", "variable-sized elements", "anti-entropy", "Bloom join", "replica synchronization", "communication complexity"]
abstract: |
  Set reconciliation protocols typically make two critical assumptions: they are designed for fixed-sized elements and they are optimized for when the difference cardinality, d, is very small. When adapting to variable-sized elements, the current practice is to synchronize fixed-size element digests. However, when the number of differences is considerable, such as after a network partition, this approach can be inefficient. Our solution is a two-stage hybrid protocol that introduces a preliminary Bloom filter step, specifically designed for this regime. The novelty of this approach, however, is in solving a core technical challenge: determining the optimal Bloom filter size without knowing d. Our solution is the Rateless Bloom Filter (RBF), a dynamic filter that naturally adapts to arbitrary symmetric differences, closely matching the communication complexity of an optimally configured static filter without requiring any prior parametrization. Our evaluation in sets of variable-sized elements shows that for Jaccard indices below 85%, our RBF-IBLT hybrid protocol reduces the total communication cost by up to over 20% compared to the state-of-the-art.
bibtex: |
  @misc{GomesB25,
    author        = {Pedro Silva Gomes and Carlos Baquero},
    title         = {Rateless Bloom Filters: Set Reconciliation for Divergent Replicas with Variable-Sized Elements},
    year          = {2025},
    eprint        = {2510.27614},
    archivePrefix = {arXiv},
    primaryClass  = {cs.DS},
    doi           = {10.48550/arXiv.2510.27614}
  }
---

## Summary

**Set reconciliation** protocols let two replicas find and exchange the elements in their symmetric difference. Most are designed for **fixed-size elements** and a **small difference** d. Real elements, such as files, transactions or records, vary in size, so the usual practice is to reconcile fixed-size digests. When replicas have diverged a lot, after a partition, blackout or long downtime, this becomes inefficient.

This paper proposes a **two-stage hybrid protocol** for that regime, and solves its key problem: how large to make the Bloom filter when d is unknown.

- **Rateless Bloom Filters (RBF).** Inspired by rateless IBLTs and **Mullin's 1990 Bloom joins**.
  - The sender streams an unbounded **partitioned Bloom filter**, one single-hash slice at a time, without waiting for acknowledgements.
  - The receiver applies an adapted **cost model** and tells the sender to stop when a new slice would find fewer new true negatives than the reconciliation stage could resolve with the same number of bits.
  - The result tracks the cost of an **optimally configured static Bloom filter**, without any estimate of d or prior parametrization.
- **Hybrid Rateless Set Reconciliation (RBF + rateless IBLT).** The three phases are unidirectional RBF streaming, bidirectional partitioning, and **rateless IBLT** reconciliation of the remaining false positives. Rateless IBLTs also need no estimate of d, so the whole protocol is **self-adapting**.
- **Evaluation** on sets of variable-sized elements, against PinSketch, Parity Bitmap Sketch and rateless IBLTs.
  - For Jaccard similarity **below 85%**, the hybrid sends **over 20% less data** than PinSketch, the state-of-the-art method with the lowest communication cost. Among methods that remain computationally tractable with large differences, the saving is over 30%.
  - For extremely similar replicas, the initial RBF slices cost too much. The authors propose starting with rateless IBLTs and switching to RBFs when divergence is large, as future work.

The paper builds on [ConflictSync]({{ '/papers/conflictsync/' | relative_url }}), which combined Bloom filters and rateless IBLTs for CRDT synchronization.

## Implementations

- [pedrogomes29/rbf](https://github.com/pedrogomes29/rbf): the authors' Rust implementation of Rateless Bloom Filters, released for reproducing the experiments (no licence declared).

## Cite this paper for

- **Rateless Bloom Filters**: Bloom filters streamed slice by slice that size themselves to an unknown set difference.
- Adapting **Mullin's Bloom-join cost model** to set reconciliation.
- **Hybrid RBF + rateless IBLT set reconciliation** for variable-sized elements and highly divergent replicas.

## Related papers (Carlos Baquero and co-authors)

- [ConflictSync: Bandwidth Efficient Synchronization of Divergent State]({{ '/papers/conflictsync/' | relative_url }}). PaPoC 2026.
- [Scalable Bloom Filters]({{ '/papers/scalable-bloom-filters/' | relative_url }}). Information Processing Letters, 2007.
- [Age-Partitioned Bloom Filters]({{ '/papers/age-partitioned-bloom-filters/' | relative_url }}). arXiv 2020.
