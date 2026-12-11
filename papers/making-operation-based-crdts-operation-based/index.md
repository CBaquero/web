---
layout: paper
title: "Making Operation-Based CRDTs Operation-Based"
description: "Pure operation-based CRDTs: replicas send only operations; a tagged reliable causal broadcast supplies causality, the state is a partially ordered log of operations (PO-Log), and causal stability enables compaction."
authors: ["Carlos Baquero", "Paulo Sérgio Almeida", "Ali Shoker"]
venue: "Distributed Applications and Interoperable Systems (DAIS 2014)"
venue_type: conference
series: "Lecture Notes in Computer Science, vol. 8460"
firstpage: 126
lastpage: 140
year: 2014
pub_date: "2014/06"
publisher: "Springer"
doi: "10.1007/978-3-662-43352-2_11"
pdf: /pdf/baquero2014-making-op-based-crdts-op-based-dais-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, March 2014), with the Springer notice linking to the final authenticated version."
other_versions:
  - label: "Extended version: Pure Operation-Based Replicated Data Types (arXiv:1710.04469, 2017)"
    url: "https://arxiv.org/abs/1710.04469"
keywords: ["pure operation-based CRDTs", "op-based CRDTs", "operation-based replication", "CRDT", "conflict-free replicated data types", "tagged reliable causal broadcast", "causal delivery", "causal stability", "PO-Log", "partially ordered log", "log compaction", "observed-remove set", "eventual consistency"]
abstract: |
  Conflict-free Replicated Datatypes (CRDT) are usually classified as either state-based or operation-based. However, the standard definition of op-based CRDTs is very encompassing, allowing even sending the full-state, blurring the distinction. We introduce pure op-based CRDTs, that can only send operations to other replicas, drawing a clear distinction from state-based ones. Datatypes with commutative operations can be trivially implemented as pure op-based CRDTs using standard reliable causal delivery. We propose an extended API – tagged reliable causal broadcast – that provides causality information upon delivery, and show how it can be used to also implement other datatypes having non-commutative operations, through the use of a PO-Log – a partially ordered log of operations – inside the datatype. A semantically-based PO-Log compaction framework, using both causality and what we denote by causal stability, allows obtaining very compact replica state for pure op-based CRDTs, while also benefiting from small message sizes.
bibtex: |
  @inproceedings{BaqueroAS14,
    author    = {Carlos Baquero and Paulo S{\'{e}}rgio Almeida and Ali Shoker},
    title     = {Making Operation-Based {CRDTs} Operation-Based},
    booktitle = {Distributed Applications and Interoperable Systems - 14th {IFIP} {WG} 6.1 International Conference, {DAIS} 2014},
    series    = {Lecture Notes in Computer Science},
    volume    = {8460},
    pages     = {126--140},
    publisher = {Springer},
    year      = {2014},
    doi       = {10.1007/978-3-662-43352-2_11}
  }
---

## Summary

CRDTs come in two flavours. **State-based** CRDTs ship and merge states. **Operation-based** CRDTs ship operations through a causal broadcast. In the standard op-based model, each operation runs in two phases: a local **prepare** that builds the message to send, and an **effect** applied at every replica. Because *prepare* may read the state arbitrarily, existing op-based designs put causality metadata in the state and in messages. A *prepare* can even return the whole state, which blurs the line with state-based CRDTs. For example, in the classic op-based observed-remove set, a remove sends the set of tagged instances it observed.

The paper introduces **pure op-based CRDTs**, in which *prepare* cannot inspect the state and **only the operation itself (with its arguments) is broadcast**:

- Datatypes whose operations all commute (such as PN-counters and grow-only sets) are trivially pure op-based over standard reliable causal delivery, with a plain sequential datatype as state.
- For datatypes with non-commuting concurrent operations (such as the add-wins observed-remove set or the multi-value register), the middleware offers **tagged reliable causal broadcast (TRCB)**, which delivers each operation with its causal timestamp. The replica state is a **PO-Log**, a partially ordered log of timestamped operations. A generic *effect* adds operations to it, and queries are evaluated over it.
- **Semantic PO-Log compaction**: a datatype-specific **obsolescence (redundancy) relation** discards operations made irrelevant by others. Examples include earlier operations on the same element of an add-wins set, or a write to a multi-value register that a later write supersedes.
- **Causal stability**: the middleware signals when a timestamp becomes **causally stable**, meaning every operation delivered from then on will causally follow it. The operation's timestamp can then be dropped. The operation then moves from the PO-Log into a plain **sequential datatype**, such as a normal set. This gives replica state close to that of a non-replicated datatype while messages stay small.

The [extended version](https://arxiv.org/abs/1710.04469), "Pure Operation-Based Replicated Data Types" (2017), develops the framework further.

## Cite this paper for

- **Pure operation-based CRDTs**: op-based CRDTs that disseminate only operations, clearly separated from state-based CRDTs.
- **Tagged reliable causal broadcast**, which exposes causal timestamps on delivery, as a middleware API for replicated datatypes.
- The **PO-Log** (partially ordered log of operations) as the state of op-based CRDTs, with **semantic compaction** through an obsolescence relation.
- Using **causal stability** to strip causality metadata and keep compact replica state in operation-based replication.

## Use in practice

- **CloudI**: the [`cloudi_crdt`](https://github.com/CloudI/CloudI/blob/develop/src/lib/cloudi_core/src/cloudi_crdt.erl) module in CloudI's core library is a POLog CRDT for replicating state among CloudI service processes. Its documentation cites the extended version of this paper ([Pure Operation-Based Replicated Data Types](https://arxiv.org/abs/1710.04469)) and the Redis integration paper below.

## Related papers (Carlos Baquero and co-authors)

- [Higher-Order Patterns in Replicated Data Types]({{ '/papers/higher-order-patterns-replicated-data-types/' | relative_url }}). PaPoC 2019, which derives flags, sets and registers from four primitive CRDTs with higher-order denotations (Causal, Lww, Set, Map).
- [Making Operation-based CRDTs Operation-based]({{ '/papers/making-operation-based-crdts-operation-based-papec/' | relative_url }}). PaPEC 2014, a two-page work-in-progress report on this work.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018, the state-based counterpart for small messages.
- [An Optimized Conflict-free Replicated Set]({{ '/papers/optimized-conflict-free-replicated-set/' | relative_url }}). INRIA RR-8083, 2012.
- [Dotted Version Vectors]({{ '/papers/dotted-version-vectors/' | relative_url }}). DAIS 2014, same proceedings.
- [Integration Challenges of Pure Operation-based CRDTs in Redis]({{ '/papers/pure-op-based-crdts-redis/' | relative_url }}). PMLDC 2016, an implementation of the model in Redis.
- [Compact Resettable Counters through Causal Stability]({{ '/papers/compact-resettable-counters/' | relative_url }}). PaPoC 2017, a resettable counter in the pure op-based model.
