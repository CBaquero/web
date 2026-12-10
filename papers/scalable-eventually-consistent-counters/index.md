---
layout: paper
title: "Scalable Eventually Consistent Counters over Unreliable Networks"
description: "Handoff Counters: an eventually consistent distributed counter (a CRDT-based mechanism) that avoids the identity explosion of G-Counters by handing off client values to lower-tier servers and garbage-collecting client entries, over unreliable networks."
authors: ["Paulo Sérgio Almeida", "Carlos Baquero"]
venue: "Distributed Computing"
venue_type: journal
volume: 32
issue: 1
firstpage: 69
lastpage: 89
year: 2019
pub_date: "2019/02"
publisher: "Springer"
doi: "10.1007/s00446-017-0322-2"
pdf: /pdf/almeida2019-handoff-counters-dc-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, December 2017; published online 19 December 2017), with the Springer notice linking to the final authenticated version."
other_versions:
  - label: "Earlier technical report: arXiv:1307.3207 (2013)"
    url: "https://arxiv.org/abs/1307.3207"
keywords: ["handoff counters", "eventually consistent distributed counters", "ECDC", "distributed counters", "CRDT", "G-Counter", "PN-Counter", "identity explosion", "garbage collection", "unreliable networks", "partition tolerance", "CAP theorem", "version vectors", "tiered topology", "eventual consistency"]
abstract: |
  Counters are an important abstraction in distributed computing, and play a central role in large scale geo-replicated systems, counting events such as web page impressions or social network "likes". Classic distributed counters, strongly consistent via linearizability, cannot be made both available and partition-tolerant, due to the CAP Theorem, being unsuitable to large scale scenarios. This paper defines Eventually Consistent Distributed Counters (ECDC) and presents an implementation of the concept, Handoff Counters, that is scalable and works over unreliable networks. By giving up the total operation ordering in classic distributed counters, ECDC implementations can be made AP in the CAP design space, while retaining the essence of counting. Handoff Counters are the first CRDT (Conflict-free Replicated Data Type) based mechanism that overcomes the identity explosion problem in naive CRDTs, such as G-Counters (where state size is linear in the number of independent actors that ever incremented the counter), by managing identities towards avoiding global propagation and garbage collecting temporary entries. The approach used in Handoff Counters is not restricted to counters, being more generally applicable to other data types with associative and commutative operations.
bibtex: |
  @article{AlmeidaB19,
    author    = {Paulo S{\'{e}}rgio Almeida and Carlos Baquero},
    title     = {Scalable Eventually Consistent Counters over Unreliable Networks},
    journal   = {Distributed Computing},
    volume    = {32},
    number    = {1},
    pages     = {69--89},
    year      = {2019},
    doi       = {10.1007/s00446-017-0322-2}
  }
---

## Summary

Counting page views, "likes" or other events at global scale needs counters that stay **available under partitions**. Strongly consistent (linearizable) counters cannot provide this, by the CAP theorem. CRDT counters such as the **G-Counter** and **PN-Counter** are available, but their state keeps **one entry per actor that ever incremented**. With many clients this is the **identity explosion** problem. Keeping the CRDT only on servers, with clients sending increments by RPC, gives up availability and exactly-once semantics over unreliable networks.

The paper first gives a formal definition of **Eventually Consistent Distributed Counters (ECDCs)**: counters with safety and liveness properties but no total order of operations, which can therefore be AP in the CAP design space. It then presents **Handoff Counters**, an ECDC implementation that is reliable, available, partition-tolerant and **scalable in the number of participants**, both active and retired:

- Nodes are arranged in **tiers**. A few tier-0 nodes, such as two per datacenter, exchange classic version vectors. Tier-1 servers serve many tier-2 clients. Only tier-0 identities are permanent, so in one example 250,000 concurrent clients need only 10 version-vector entries.
- A node **hands off** its accumulated count to a lower-tier node through a **slot and token** protocol that works over lossy, duplicating and reordering channels. A client can switch to another server, or complete the handoff through a third node, so a single reachable server suffices.
- Once a handoff completes, the **client's entries are garbage-collected**, so identities never spread through the whole system and clients can **retire** without leaving permanent state.
- Unlike standard CRDTs, the mechanism is **non-symmetric**: replicas do not all converge to the same state. Values flow towards tier 0, and aggregated results flow back up.

The paper proves correctness and evaluates scalability with discrete-event simulation, including client churn, switching servers and permanent retirement. Server state stays bounded where naive designs grow linearly. The handoff technique also applies to other datatypes with **associative and commutative** operations.

## Cite this paper for

- **Handoff Counters** and the definition of **Eventually Consistent Distributed Counters (ECDC)**.
- The **identity explosion problem** of CRDT counters such as G-Counters and PN-Counters, and a way to solve it by **identity containment and garbage collection**.
- **Exactly-once handoff of values over unreliable networks** (loss, duplication, reordering) without consensus, using a slot/token protocol.
- **Tiered, non-symmetric** CRDT-based replication for very large numbers of transient clients.

## Implementations

- [Handoff Counters Simulator](https://github.com/pssalmeida/handoff_counter_simulator-rs), a Rust discrete-event simulator of Handoff Counters by the first author.

## Related papers (Carlos Baquero and co-authors)

- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018.
- [Exactly-Once Quantity Transfer]({{ '/papers/exactly-once-quantity-transfer/' | relative_url }}). SRDS Workshops 2015, which generalizes the handoff idea to transfers of any splittable quantity.
- [Borrowing an Identity for a Distributed Counter]({{ '/papers/borrowing-identity-distributed-counter/' | relative_url }}). PaPoC 2017, a simpler two-layer alternative for retiring transient nodes.
- [Interval Tree Clocks]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008, another approach to managing identities in dynamic systems.
