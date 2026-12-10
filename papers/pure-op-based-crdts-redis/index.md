---
layout: paper
title: "Integration Challenges of Pure Operation-based CRDTs in Redis"
description: "Experience report on adding multi-master replication to Redis with pure operation-based CRDTs: a request handler, a tagged reliable causal broadcast layer over ZeroMQ, and a CRDT layer with POLog compaction and causal stability, while keeping the Redis client API."
authors: ["Georges Younes", "Ali Shoker", "Paulo Sérgio Almeida", "Carlos Baquero"]
venue: "First Workshop on Programming Models and Languages for Distributed Computing (PMLDC '16)"
venue_type: conference
firstpage: 1
lastpage: 4
year: 2016
pub_date: "2016/07"
publisher: "ACM"
doi: "10.1145/2957319.2957375"
pdf: /pdf/younes2016-pure-op-crdts-redis-pmldc-authorversion.pdf
pdf_version: "Author's version (camera-ready, June 2016), posted for personal use with the ACM notice."
keywords: ["pure operation-based CRDTs", "Redis", "multi-master replication", "tagged reliable causal broadcast", "causal stability", "PO-Log", "ZeroMQ", "observed-remove set", "CRDT", "eventual consistency"]
abstract: |
  Pure operation-based (op-based) Conflict-free Replicated Data Types (CRDTs) are generic and very efficient as they allow for compact solutions in both sent messages and state size. Although the pure op-based model looks promising, it is still not fully understood in terms of practical implementation. In this paper, we explain the challenges faced in implementing pure op-based CRDTs in a real system: the well-known in-memory cache key-value store Redis. Our purpose of choosing Redis is to implement a multi-master replication feature, which the current system lacks. The experience demonstrates that pure op-based CRDTs can be implemented in existing systems with minor changes in the original API.
bibtex: |
  @inproceedings{YounesSAB16,
    author    = {Georges Younes and Ali Shoker and Paulo S{\'{e}}rgio Almeida and Carlos Baquero},
    title     = {Integration Challenges of Pure Operation-based {CRDTs} in {Redis}},
    booktitle = {First Workshop on Programming Models and Languages for Distributed Computing, PMLDC@ECOOP 2016},
    pages     = {1--4},
    publisher = {{ACM}},
    year      = {2016},
    doi       = {10.1145/2957319.2957375}
  }
---

## Summary

In 2016, Redis replicated only through asynchronous master-slave schemes (Redis Sentinel and Redis Cluster). This short experience report describes a prototype that adds **multi-master replication** to Redis using [pure operation-based CRDTs]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). In that model, messages carry only the operation and its arguments, and the causal metadata comes from the broadcast middleware.

- **Architecture.** Three layers are integrated into the Redis server:
  - a **request handler** that turns client commands into operations;
  - a **tagged reliable causal broadcast (TRCB)** layer that timestamps operations and delivers them exactly once, in causal order, to all nodes;
  - a **CRDT layer** that keeps a **PO-Log** of timestamped operations and compacts it in two phases: it removes redundant operations, then moves causally stable operations into the ordinary Redis data types.
- **Keeping the Redis API.** CRDTs are used only transiently, for replication. The data ends up in the native Redis types, which act as the sequential data types of the pure op-based model. Most types are supported (keys, strings, sets, hashes, bitmaps, HyperLogLogs), but not sorted sets or lists. For sets, an observed-remove set maps onto the Redis Set: `SADD` and `SREM` are reused unchanged, and only `SMEMBERS` has to combine the PO-Log with the stored set.
- **Causal stability.** Each node keeps a matrix of the last version vector delivered from every node. Their pointwise minimum gives a stable version vector, and operations that precede it are stable.
- **Messaging.** Redis Cluster's pub/sub was unsuitable: every publish is broadcast over the cluster bus, and that bus protocol is undocumented. The prototype instead builds reliable causal delivery over **ZeroMQ** best-effort pub/sub.

The report's lessons:
- pure op-based CRDTs are easy to implement, being generic across data types;
- integrating them into an existing system is harder when the legacy API must stay intact;
- the modular three-layer design can be reused to add multi-master replication to other systems.

## Cite this paper for

- An early **implementation experience of pure operation-based CRDTs** in a real system.
- Adding **multi-master (active-active) replication to Redis** with CRDTs while **preserving the client API**.
- A practical design for **tagged reliable causal broadcast** and **causal-stability detection** (last-timestamp matrix and stable version vector).

## Use in practice

- **CloudI**: the [`cloudi_crdt`](https://github.com/CloudI/CloudI/blob/develop/src/lib/cloudi_core/src/cloudi_crdt.erl) module in CloudI's core library is a POLog CRDT used to replicate state among CloudI service processes. Its documentation cites this paper together with the extended version of the pure operation-based CRDTs paper.

## Related papers (Carlos Baquero and co-authors)

- [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). DAIS 2014, the pure op-based model implemented here.
- [Compact Resettable Counters through Causal Stability]({{ '/papers/compact-resettable-counters/' | relative_url }}). PaPoC 2017, another use of causal stability in pure op-based CRDTs.
- [An Optimized Conflict-free Replicated Set]({{ '/papers/optimized-conflict-free-replicated-set/' | relative_url }}). INRIA RR-8083, 2012.
