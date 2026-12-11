---
layout: paper
title: "Exactly-Once Quantity Transfer"
description: "A protocol for transferring a quantity (e.g., part of a counter, escrow or real number) between nodes exactly once over an unreliable network that loses, duplicates and reorders messages, using idempotent slot/token exchanges and no global synchronization; applied to averaging across nodes."
authors: ["Ali Shoker", "Paulo Sérgio Almeida", "Carlos Baquero"]
venue: "2015 IEEE 34th Symposium on Reliable Distributed Systems Workshop (SRDSW)"
venue_type: conference
firstpage: 68
lastpage: 73
year: 2015
pub_date: "2015/09"
publisher: "IEEE"
doi: "10.1109/SRDSW.2015.10"
pdf: /pdf/shoker2015-exactly-once-quantity-transfer-srdsw-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, July 2015), with the IEEE notice."
keywords: ["exactly-once", "quantity transfer", "idempotence", "escrow", "redistribution protocol", "demarcation protocol", "commutative monoids", "unreliable networks", "handoff counters", "network partitions", "averaging"]
abstract: |
  Strongly consistent systems supporting distributed transactions can be prone to high latency and do not tolerate partitions. The present trend of using weaker forms of consistency, to achieve high availability, poses notable challenges in writing applications due to the lack of linearizability, e.g., to ensure global invariants, or perform mutator operations on a distributed datatype. This paper addresses a specific problem: the exactly-once transfer of a "quantity" from one node to another on an unreliable network (coping with message duplication, loss, or reordering) and without any form of global synchronization. This allows preserving a global property (the sum of quantities remains unchanged) without requiring global linearizability and only through using pairwise interactions between nodes, therefore allowing partitions in the system. We present the novel quantity-transfer algorithm while focusing on a specific use-case: a redistribution protocol to keep the quantities in a set of nodes balanced; in particular, averaging a shared real number across nodes. Since this is a work in progress, we briefly discuss the correctness of the protocol, and we leave potential extensions and empirical evaluations for future work.
bibtex: |
  @inproceedings{ShokerAB15,
    author    = {Ali Shoker and Paulo S{\'{e}}rgio Almeida and Carlos Baquero},
    title     = {Exactly-Once Quantity Transfer},
    booktitle = {2015 {IEEE} 34th Symposium on Reliable Distributed Systems Workshop, {SRDS} Workshop 2015},
    pages     = {68--73},
    publisher = {{IEEE}},
    year      = {2015},
    doi       = {10.1109/SRDSW.2015.10}
  }
---

## Summary

Some distributed data types hold a **quantity that is partitioned among nodes** rather than replicated, for example tickets in stock, an escrow, a counter or a multiset. Each node can operate on its local part without coordination. A global invariant, such as a non-negative total, then follows from local invariants. Over time the parts become unbalanced, and nodes need to **move quantity between them**. The transfer must happen **exactly once**, or the total is lost or inflated. Earlier redistribution protocols, such as the demarcation protocol, were not immune to message duplication. Generic exactly-once delivery either keeps state that grows with the number of messages or needs a three-way handshake per connection.

This work-in-progress paper gives a quantity-transfer protocol for networks that **lose, duplicate and reorder messages**, using only **pairwise interactions** and no global synchronization, so it tolerates partitions.

- **Payloads are commutative monoids** with a user-defined *split* function (a quantity *x* splits into a kept part and a sent part that add back to *x*) and a *needs* function that drives load balancing.
- **Idempotent slot/token exchange**, adapting the three-way handshake:
  1. the receiver creates a **slot**, a receptor for a specific sender tagged with logical clocks;
  2. the sender, on seeing the matching slot, splits off part of its quantity into a **token** and advances its clock;
  3. the receiver adds the token's quantity to its value and removes the slot;
  4. the sender garbage-collects the token once it sees the slot is gone.

  Clock checks make duplicates and reordered messages harmless at every step. After a transfer, each node keeps only its identifier and one or two counters.
- **Use case.** A periodic redistribution policy that averages a shared real number across nodes.
- **Correctness.** Informal arguments for safety (no quantity lost or created under duplication, reordering or "lost resources") and liveness, assuming eventual delivery.

The idea comes from [Handoff Counters]({{ '/papers/scalable-eventually-consistent-counters/' | relative_url }}). This paper generalizes it to transfers in any "splittable" data type, with applications such as stock escrow, token transfers and service handoffs.

## Cite this paper for

- **Exactly-once transfer of quantities** between nodes over **unreliable networks** (loss, duplication, reordering), without global synchronization.
- **Idempotent redistribution** of escrows or partitioned resources, as an alternative to the demarcation protocol.
- Using **commutative monoids with split** as the abstraction for partitionable quantities.

## Implementations

- [vitorenesduarte/exactly-once](https://github.com/vitorenesduarte/exactly-once): a C++ implementation of the slot/token protocol over UDP, with Docker-based network-fault experiments.

## Related papers (Carlos Baquero and co-authors)

- [Aggregation Protocols in Light of Reliable Communication]({{ '/papers/aggregation-protocols-reliable-communication/' | relative_url }}). NCA 2017, an empirical comparison of Push-Sum, Flow Updating and DRG under loss, duplication and partitions, with and without an exactly-once layer.
- [Scalable Eventually Consistent Counters over Unreliable Networks]({{ '/papers/scalable-eventually-consistent-counters/' | relative_url }}). Distributed Computing 2019, the Handoff Counters that inspired this protocol.
- [Life Beyond Distributed Transactions on the Edge]({{ '/papers/life-beyond-distributed-transactions-edge/' | relative_url }}). MECC 2016, which points to this protocol for exactly-once delivery at the edge.
- [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}). JPDC 2015, another approach to averaging over unreliable networks.
