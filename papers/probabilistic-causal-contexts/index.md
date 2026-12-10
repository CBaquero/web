---
layout: paper
title: "Probabilistic Causal Contexts for Scalable CRDTs"
description: "Replaces the version-vector-like causal context of causal CRDTs with an Age-Partitioned Bloom Filter, so causality metadata no longer grows with the number of replicas and replica identities need not be managed; accuracy instead depends on divergence between synchronizations and the configured filter size."
authors: ["Pedro Henrique Fernandes", "Carlos Baquero"]
venue: "Proceedings of the 10th Workshop on Principles and Practice of Consistency for Distributed Data (PaPoC 2023)"
venue_type: conference
firstpage: 1
lastpage: 8
year: 2023
pub_date: "2023/05/08"
publisher: "ACM"
doi: "10.1145/3578358.3591331"
open_copy_url: "https://repositorio.inesctec.pt/handle/123456789/14813"
open_copy_label: "Earlier version, open access in the INESC TEC repository. It has the same abstract, but it is longer (9 pages, 9 figures) and its body differs from the published 8-page paper."
keywords: ["CRDT", "causal context", "causality metadata", "Bloom filters", "Age-Partitioned Bloom Filters", "probabilistic data structures", "eventual consistency", "add-wins set", "scalability", "anonymous replicas"]
abstract: |
  Conflict-free Replicated Data Types (CRDTs) are useful to allow a distributed system to operate on data even when partitions occur, and thus preserve operational availability. Most CRDTs need to track whether data evolved concurrently at different nodes and needs to be reconciled; this requires storing causality metadata that is proportional to the number of nodes. In this paper, we try to overcome this limitation by introducing a stochastic mechanism that is no longer linear on the number of nodes, but whose accuracy is now tied to how much divergence occurs between synchronizations. This provides a new tool that can be useful in deployments with many anonymous nodes and frequent synchronizations. However, there is an underlying trade-off with classic deterministic solutions, since the approach is now probabilistic and the accuracy depends on the configurable metadata space size.
bibtex: |
  @inproceedings{FernandesB23,
    author    = {Pedro Henrique Fernandes and Carlos Baquero},
    title     = {Probabilistic Causal Contexts for Scalable {CRDTs}},
    booktitle = {Proceedings of the 10th Workshop on Principles and Practice of Consistency for Distributed Data, PaPoC 2023},
    pages     = {1--8},
    publisher = {{ACM}},
    year      = {2023},
    doi       = {10.1145/3578358.3591331}
  }
---

## Summary

**Causal CRDTs**, such as add-wins sets, keep a **causal context**: the set of event identifiers ("dots") a replica has seen. Today it is encoded much like a **version vector**. That costs space **linear in the number of replicas**, needs replica identities, and is awkward to manage when membership churns.

This paper replaces the deterministic causal context with a **probabilistic** one.

- **Age-Partitioned Bloom Filter (APBF) as causal context.** An APBF represents a **sliding window** over a stream of insertions, so old dots are gradually forgotten and the structure keeps a **fixed size**. The design is tested on a state-based **Add-Wins Set**.
- **Union strategies.** Merging replicas needs set union, which Bloom-filter variants don't normally support. The paper defines three bitwise-OR strategies for APBFs: merging **all slices**, only the **active slices**, or only the **current generation**. The last one keeps a duplicate bit space for each active slice.
- **Random event identifiers.** Dots can be random fixed-length byte strings instead of (replica, counter) pairs. Replicas can then stay **anonymous**, with no identity or membership management.
- **Evaluation** (simulation, comparing deterministic and probabilistic add-wins sets).
  - **Memory:** compared with a fixed vector of 64-bit counters, an APBF breaks even only at about 750 replicas (2048-dot capacity) or 1400 replicas (4096). Against a map of 128-bit UUIDs to counters, as needed under churn, it breaks even at about 125 and 250 replicas.
  - **Errors** (16 replicas, 1% churn): with 80% of operations being synchronizations, only about 2–3% of synchronizations introduce a new inconsistency. With 40% synchronizations this rises to about 20% for the active-slices and current-generation strategies. The **current generation** strategy is the most robust overall.

The approach suits deployments with **many anonymous nodes and frequent synchronization**. It trades exactness for metadata whose size is configurable rather than linear in the number of replicas.

## Implementations

The paper cites the first author's Rust code (research prototypes, no licence declared):

- [A77377/filte-rs](https://github.com/A77377/filte-rs): an Age-Partitioned Bloom Filter in Rust.
- [A77377/delta-crdts](https://github.com/A77377/delta-crdts): hybrid (classic and probabilistic) delta-state causal CRDTs.
- [A77377/probabilistic-aworset-sim](https://github.com/A77377/probabilistic-aworset-sim): the simulator comparing classic and probabilistic add-wins/observed-remove sets.

## Cite this paper for

- **Probabilistic causal contexts**: Bloom-filter-based causality metadata for CRDTs that does not grow with the number of replicas.
- Using **Age-Partitioned Bloom Filters** with **union strategies**, so that sliding-window filters can be merged.
- **Anonymous replicas** for causal CRDTs through random event identifiers, and the resulting accuracy/space trade-off.

## Related papers (Carlos Baquero and co-authors)

- [Age-Partitioned Bloom Filters]({{ '/papers/age-partitioned-bloom-filters/' | relative_url }}). arXiv 2020, the filter used here.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018, which describes causal contexts and causal CRDTs.
- [An Optimized Conflict-free Replicated Set]({{ '/papers/optimized-conflict-free-replicated-set/' | relative_url }}). arXiv 2012, the add-wins set with version-vector metadata.
- [Scalable Bloom Filters]({{ '/papers/scalable-bloom-filters/' | relative_url }}). Information Processing Letters, 2007.
