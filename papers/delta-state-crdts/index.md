---
layout: paper
title: "Delta State Replicated Data Types"
description: "Delta-state CRDTs (δ-CRDTs): state-based CRDTs that ship small delta-states instead of the full state."
authors: ["Paulo Sérgio Almeida", "Ali Shoker", "Carlos Baquero"]
venue: "Journal of Parallel and Distributed Computing"
venue_type: journal
volume: 111
firstpage: 162
lastpage: 173
year: 2018
pub_date: "2018/01"
publisher: "Elsevier"
doi: "10.1016/j.jpdc.2017.08.003"
pdf: /pdf/almeida2018-delta-state-crdts-jpdc-accepted.pdf
pdf_version: "Author's accepted manuscript (June 2017), made available under the CC BY-NC-ND 4.0 license."
other_versions:
  - label: "Earlier preprint (2016, before peer review): arXiv:1603.01529"
    url: "https://arxiv.org/abs/1603.01529"
keywords: ["delta-state CRDT", "δ-CRDT", "delta CRDT", "CRDT", "conflict-free replicated data types", "state-based CRDT", "anti-entropy", "eventual consistency", "causal consistency", "join decomposition", "dot store", "causal context", "add-wins set", "observed-remove set", "multi-value register", "CRDT map"]
abstract: |
  Conflict-free Replicated Data Types (CRDTs) are distributed data types that make eventual consistency of a distributed object possible and non ad-hoc. Specifically, state-based CRDTs ensure convergence through disseminating the entire state, that may be large, and merging it to other replicas. We introduce Delta State Conflict-Free Replicated Data Types (δ-CRDT) that can achieve the best of both worlds: small messages with an incremental nature, as in operation-based CRDTs, disseminated over unreliable communication channels, as in traditional state-based CRDTs. This is achieved by defining δ-mutators to return a delta-state, typically with a much smaller size than the full state, that to be joined with both local and remote states. We introduce the δ-CRDT framework, and we explain it through establishing a correspondence to current state-based CRDTs. In addition, we present an anti-entropy algorithm for eventual convergence, and another one that ensures causal consistency. Finally, we introduce several δ-CRDT specifications of both well-known replicated datatypes and novel datatypes, including a generic map composition.
bibtex: |
  @article{AlmeidaSB18,
    author    = {Paulo S{\'{e}}rgio Almeida and Ali Shoker and Carlos Baquero},
    title     = {Delta State Replicated Data Types},
    journal   = {Journal of Parallel and Distributed Computing},
    volume    = {111},
    pages     = {162--173},
    year      = {2018},
    doi       = {10.1016/j.jpdc.2017.08.003}
  }
---

## Summary

There are two classic kinds of CRDTs, and each has a weakness. **State-based CRDTs** tolerate message loss, duplication and reordering, because merge is idempotent, commutative and associative, but every synchronization ships the whole state, which can be large. **Operation-based CRDTs** send small messages, but they need a reliable, exactly-once, causally ordered delivery layer.

**Delta-state CRDTs (δ-CRDTs)** get the best of both. Each update is a **δ-mutator** that returns a small **delta-state** instead of the full new state. The delta is itself an element of the same join-semilattice, so it can be joined into the local state and shipped to other replicas. There it is merged with the same join used for full states. Deltas can be grouped into **delta-groups** and sent over unreliable channels, keeping the robustness of state-based CRDTs while sending messages about as small as those of operation-based ones.

The paper:

- defines δ-CRDTs and the δ-mutators, and shows how they correspond to standard state-based CRDTs, with conditions under which a δ-CRDT is equivalent to its state-based counterpart;
- gives an **anti-entropy algorithm** for eventual convergence, and a second one that provides **causal consistency**, needed for designs such as observed-remove sets;
- introduces **causal δ-CRDTs** built from **dot stores** and a compressible **causal context**;
- presents a portfolio of designs: counters (PN-Counter, lexicographic counter), grow-only and two-phase sets, an add-wins LWW set, an enable-wins flag, a multi-value register, **add-wins and remove-wins observed-remove sets**, and a **recursive map** that embeds causal δ-CRDTs. The map formalizes the map design introduced in Riak 2.0.

## Cite this paper for

- **Delta-state CRDTs / δ-CRDTs / delta CRDTs**, δ-mutators, delta-states and delta-groups.
- **Bandwidth-efficient synchronization** of state-based CRDTs over unreliable channels.
- **Anti-entropy protocols** for CRDTs, including the causally consistent variant.
- **Dot stores and causal contexts** as building blocks for optimized observed-remove sets, multi-value registers, flags and composable maps.

## Use in practice

- **Akka Distributed Data**: replicated data types can implement [`DeltaReplicatedData`](https://doc.akka.io/api/akka-core/2.8/akka/cluster/ddata/DeltaReplicatedData.html), so that only deltas, not full states, are replicated (see also the [Distributed Data guide](https://doc.akka.io/docs/akka/current/typed/distributed-data.html)).
- **Elixir**: [DeltaCrdt](https://github.com/derekkraan/delta_crdt_ex) is a key/value store based on delta CRDTs. It is the foundation of the Horde distributed supervisor and registry.
- **Reference implementation**: [delta-enabled-crdts](https://github.com/CBaquero/delta-enabled-crdts) is a C++ library with delta-mutators for many of the paper's designs.

## Related papers (Carlos Baquero and co-authors)

- [Cache Merging as a Convergent Replicated State for Multi-Agent Latent Reasoning]({{ '/papers/cache-merging-convergent-latent-reasoning/' | relative_url }}). arXiv 2026, with Luís Brito, which applies state-based CRDTs to merging LLM agents' KV-cache state.
- [Probabilistic Causal Contexts for Scalable CRDTs]({{ '/papers/probabilistic-causal-contexts/' | relative_url }}). PaPoC 2023, which uses Age-Partitioned Bloom Filters as CRDT causal contexts.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011, the paper that defined CRDTs.
- [Efficient State-based CRDTs by Delta-Mutation]({{ '/papers/efficient-state-based-crdts-delta-mutation/' | relative_url }}). NETYS 2015, the earlier conference version of this work.
- [Efficient State-based CRDTs by Decomposition]({{ '/papers/efficient-state-based-crdts-decomposition/' | relative_url }}). PaPEC 2014, the first work-in-progress report on δ-CRDTs.
- [Efficient Synchronization of State-based CRDTs]({{ '/papers/efficient-synchronization-state-based-crdts/' | relative_url }}). ICDE 2019, join decompositions and optimal deltas.
- [Practical Evaluation of the Lasp Programming Model at Large Scale]({{ '/papers/lasp-large-scale-evaluation/' | relative_url }}). PPDP 2017, which evaluates delta-based dissemination on up to 1024 nodes.
- [ConflictSync: Bandwidth Efficient Synchronization of Divergent State](https://arxiv.org/abs/2505.01144). PaPoC 2026.
