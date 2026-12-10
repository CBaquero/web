---
layout: paper
title: "Efficient Synchronization of State-based CRDTs"
description: "Join decompositions and optimal deltas for state-based CRDTs, and two fixes (BP and RR) that remove redundant state from delta-based synchronization."
authors: ["Vitor Enes", "Paulo Sérgio Almeida", "Carlos Baquero", "João Leitão"]
venue: "2019 IEEE 35th International Conference on Data Engineering (ICDE)"
venue_type: conference
firstpage: 148
lastpage: 159
year: 2019
pub_date: "2019/04"
publisher: "IEEE"
doi: "10.1109/ICDE.2019.00022"
pdf: /pdf/enes2019-efficient-sync-crdts-icde-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready version, February 2019), with the IEEE copyright notice."
other_versions:
  - label: "arXiv:1803.02750 (v3 matches the ICDE text)"
    url: "https://arxiv.org/abs/1803.02750"
keywords: ["CRDT", "state-based CRDT", "delta-based CRDT", "delta-state CRDT", "join decomposition", "irredundant join decomposition", "join-irreducible", "optimal deltas", "optimal delta-mutators", "anti-entropy", "synchronization", "replication", "eventual consistency", "lattice", "distributive lattice", "Scuttlebutt"]
abstract: |
  To ensure high availability in large scale distributed systems, Conflict-free Replicated Data Types (CRDTs) relax consistency by allowing immediate query and update operations at the local replica, with no need for remote synchronization. State-based CRDTs synchronize replicas by periodically sending their full state to other replicas, which can become extremely costly as the CRDT state grows. Delta-based CRDTs address this problem by producing small incremental states (deltas) to be used in synchronization instead of the full state. However, current synchronization algorithms for delta-based CRDTs induce redundant wasteful delta propagation, performing worse than expected, and surprisingly, no better than state-based. In this paper we: 1) identify two sources of inefficiency in current synchronization algorithms for delta-based CRDTs; 2) bring the concept of join decomposition to state-based CRDTs; 3) exploit join decompositions to obtain optimal deltas and 4) improve the efficiency of synchronization algorithms; and finally, 5) experimentally evaluate the improved algorithms.
bibtex: |
  @inproceedings{EnesABL19,
    author    = {Vitor Enes and Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Jo{\~{a}}o Leit{\~{a}}o},
    title     = {Efficient Synchronization of State-based {CRDTs}},
    booktitle = {35th {IEEE} International Conference on Data Engineering, {ICDE} 2019, Macao, April 8-11, 2019},
    pages     = {148--159},
    publisher = {{IEEE}},
    year      = {2019},
    doi       = {10.1109/ICDE.2019.00022}
  }
---

## Summary

[Delta-state CRDTs]({{ '/papers/delta-state-crdts/' | relative_url }}) promise state-based robustness with operation-based message sizes: replicas exchange small deltas instead of full states. In experiments, however, the classic delta-propagation algorithm often sent **as much data as plain state-based synchronization**, and used more memory. This paper explains why and fixes it.

**Two sources of redundancy.** In the classic algorithm, a replica merges received deltas into its buffer and forwards them again. This causes:

- **back-propagation**: a delta-group is sent back to the replica it came from. The **BP** optimization avoids this.
- **redundant forwarding**: in networks with cycles, parts of a received delta-group that the replica already knows are forwarded anyway. The **RR** optimization *removes redundant state in received δ-groups* before storing and forwarding them.

BP is enough in acyclic topologies. In topologies with cycles, which are the norm when there are alternative paths for fault tolerance, RR is essential.

**Join decompositions and optimal deltas.** To remove redundancy precisely, the paper brings the lattice concept of **join decomposition** to state-based CRDTs. A state is decomposed into **join-irreducible** states, the smallest pieces that cannot be obtained by joining others, and for the CRDTs considered the paper shows that every state has a **unique irredundant join decomposition**. This gives:

- the **optimal delta** between two states: the smallest state that, joined with the recipient's state, gives the same result as joining the sender's full state. It is the "difference" used by RR and for state-driven synchronization.
- **optimal δ-mutators**, which return the minimal delta for each update.

**Evaluation.** Experiments on a Kubernetes cluster compare state-based synchronization, classic delta-based synchronization, Scuttlebutt variants and operation-based synchronization on counters, sets and maps over tree and mesh topologies. A Twitter-clone (Retwis) workload runs on 50 nodes.

- With BP + RR, delta-based synchronization reduced transmission by up to 94% relative to state-based.
- Vector-based alternatives (Scuttlebutt, op-based) spent over 75% of their traffic on metadata, against as little as 7.7% for delta-based synchronization.
- Under contention, classic delta-based synchronization had up to 7.9× the CPU overhead of BP + RR.

## Cite this paper for

- **Join decompositions** and **irredundant join decompositions** of state-based CRDT states (join-irreducible states).
- **Optimal deltas** (minimal "differences" between lattice states) and **optimal δ-mutators**.
- The inefficiency of classic delta-based anti-entropy, and the **BP (avoid back-propagation)** and **RR (remove redundant state)** optimizations.
- Experimental comparison of **state-based, delta-based, Scuttlebutt and operation-based** synchronization, including metadata overheads.

## Artifacts

- Experiments and instructions to reproduce them: [vitorenesduarte/exp](https://github.com/vitorenesduarte/exp).

## Related papers (Carlos Baquero and co-authors)

- [ConflictSync: Bandwidth Efficient Synchronization of Divergent State]({{ '/papers/conflictsync/' | relative_url }}). PaPoC 2026, set reconciliation over join decompositions with Bloom filters and rateless IBLTs.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018, the δ-CRDT framework this paper builds on.
- [Join Decompositions for Efficient Synchronization of CRDTs after a Network Partition]({{ '/papers/join-decompositions-crdt-synchronization/' | relative_url }}). PMLDC 2016, the work-in-progress report that introduced join decompositions.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [ConflictSync: Bandwidth Efficient Synchronization of Divergent State](https://arxiv.org/abs/2505.01144). PaPoC 2026.
- [Rateless Bloom Filters: Set Reconciliation for Divergent Replicas with Variable-Sized Elements](https://arxiv.org/abs/2510.27614).
