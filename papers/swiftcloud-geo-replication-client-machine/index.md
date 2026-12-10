---
layout: paper
title: "SwiftCloud: Fault-Tolerant Geo-Replication Integrated all the Way to the Client Machine"
description: "Workshop paper on SwiftCloud, a transactional cloud store that extends geo-replication to client machines: clients cache CRDT objects and commit causally consistent, mergeable transactions locally, while a client-assisted failover protocol preserves causal consistency when a client switches data centres."
authors: ["Nuno Preguiça", "Marek Zawirski", "Annette Bieniusa", "Sérgio Duarte", "Valter Balegas", "Carlos Baquero", "Marc Shapiro"]
venue: "2014 IEEE 33rd International Symposium on Reliable Distributed Systems Workshops (SRDSW), Workshop on Planetary-Scale Distributed Systems (W-PSDS)"
venue_type: conference
firstpage: 30
lastpage: 33
year: 2014
pub_date: "2014/10"
publisher: "IEEE"
doi: "10.1109/SRDSW.2014.33"
open_copy_url: "https://inria.hal.science/hal-00870225"
open_copy_label: "Extended technical report (INRIA RR-8347, 2013; also arXiv:1310.3107). This is the longer version, with author order Zawirski et al.; we found no author copy of the 4-page workshop paper."
other_versions:
  - label: "arXiv:1310.3107 (the extended technical report)"
    url: "https://arxiv.org/abs/1310.3107"
keywords: ["SwiftCloud", "geo-replication", "client-side caching", "causal consistency", "Transactional Causal+ Consistency", "CRDT", "mergeable transactions", "fault tolerance", "failover", "mobile and web applications"]
abstract_heading: "Abstract (of the extended technical report, arXiv:1310.3107)"
abstract: |
  Client-side logic and storage are increasingly used in web and mobile applications to improve response time and availability. Current approaches tend to be ad-hoc and poorly integrated with the server-side logic. We present a principled approach to integrate client- and server-side storage. We support mergeable and strongly consistent transactions that target either client or server replicas and provide access to causally-consistent snapshots efficiently. In the presence of infrastructure faults, a client-assisted failover solution allows client execution to resume immediately and seamlessly access consistent snapshots without waiting. We implement this approach in SwiftCloud, the first transactional system to bring geo-replication all the way to the client machine. Example applications show that our programming model is useful across a range of application areas. Our experimental evaluation shows that SwiftCloud provides better fault tolerance and at the same time can improve both latency and throughput by up to an order of magnitude, compared to classical geo-replication techniques.
bibtex: |
  @inproceedings{PreguicaZBDBBS14,
    author    = {Nuno M. Pregui{\c{c}}a and Marek Zawirski and Annette Bieniusa and S{\'{e}}rgio Duarte and Valter Balegas and Carlos Baquero and Marc Shapiro},
    title     = {SwiftCloud: Fault-Tolerant Geo-Replication Integrated all the Way to the Client Machine},
    booktitle = {33rd {IEEE} International Symposium on Reliable Distributed Systems Workshops, {SRDS} Workshops 2014},
    pages     = {30--33},
    publisher = {{IEEE} Computer Society},
    year      = {2014},
    doi       = {10.1109/SRDSW.2014.33}
  }
---

## Summary

Geo-replicated cloud stores put data in several data centres (DCs), but even the closest DC is often tens to hundreds of milliseconds away, and mobile clients can be disconnected for long periods. Applications therefore cache data on the client, usually in ad hoc ways that weaken consistency. **SwiftCloud** is the first transactional system to extend **geo-replication all the way to the client machine**.

This 4-page workshop paper presents SwiftCloud. The points below are drawn from the extended technical report (INRIA RR-8347), linked as the open copy.

- **Architecture.** DCs replicate every object, and client nodes cache a subset of objects. Clients use a key-object API in which objects are **CRDTs**, updated through effect operations.
- **Transactions.**
  - **Mergeable** transactions run in the client cache, read a **causally consistent snapshot**, and commit locally without waiting for a DC.
  - **Strongly consistent** transactions, and **stored transactions** for data-heavy work, run at the DC.
  - The guarantee is **Transactional Causal+ Consistency**.
- **Compact metadata.** Naively, client replicas would need vector-clock entries proportional to the number of replicas. In SwiftCloud a node's causal status is encoded in one vector clock. That vector stays small because clients connect only to DCs, the set of DCs is small and static, and transaction processing within a DC is linearisable.
- **Client-assisted failover.** A client, besides its own updates, observes only updates from others that are already **stable**, stored at several DCs. If its DC fails, it can switch to another DC and resume at once: it replays its own updates, and the new DC already has everything else the client depends on. No consistency is retracted, and no write waits for a quorum.
- **Evaluation.** Three DCs on two continents with hundreds of clients, plus social-network and collaborative-document applications. With enough locality, latency and throughput improve by up to an **order of magnitude** over classical geo-replication. The extra staleness from the failover scheme stays below 1% of reads.

The design was later developed further in "Write Fast, Read in the Past: Causal Consistency for Client-side Applications" (Middleware 2015).

## Implementations

- [SyncFree/SwiftCloud](https://github.com/SyncFree/SwiftCloud): the authors' research prototype (Java, Apache-2.0). Its README cites this work and the later Middleware 2015 paper, and describes the code as far from production ready.

## Cite this paper for

- **Geo-replication extended to client machines**: client caches as replicas with causally consistent, CRDT-based transactions that commit locally.
- **Client-assisted failover** that keeps causal consistency across DC failures without waiting for quorum writes.
- Combining mergeable (CRDT) and strongly consistent transactions in one cloud store.

## Related papers (Carlos Baquero and co-authors)

- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [Brief Announcement: Semantics of Eventually Consistent Replicated Sets]({{ '/papers/semantics-eventually-consistent-replicated-sets/' | relative_url }}). DISC 2012.
- [An Optimized Conflict-free Replicated Set]({{ '/papers/optimized-conflict-free-replicated-set/' | relative_url }}). INRIA RR-8083 / arXiv 2012.
