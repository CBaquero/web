---
layout: paper
title: "Implementing Range Queries with a Decentralized Balanced Tree over Distributed Hash Tables"
description: "DHTs only support exact-key lookup. The paper supports range queries by building a B+-tree-like Decentralized Balanced Tree (DEB tree) on top of any DHT, with blocks stored under hashed (level, min-limit) ids, timestamped get/put to detect concurrent updates, and client caching of internal blocks. Simulations show block occupancy is the same for uniform and highly clustered data, and query cost depends on the number of matching items, not the range size."
authors: ["Nuno Lopes", "Carlos Baquero"]
venue: "Network-Based Information Systems (NBiS 2007)"
venue_type: conference
series: "Lecture Notes in Computer Science"
volume: 4658
firstpage: 197
lastpage: 206
year: 2007
pub_date: "2007/09"
publisher: "Springer"
doi: "10.1007/978-3-540-74573-0_21"
pdf: /pdf/lopes2007-range-queries-deb-tree-nbis-authorversion.pdf
pdf_version: "Authors' accepted manuscript (camera-ready of June 2007), with the Springer notice."
keywords: ["distributed hash tables", "range queries", "peer-to-peer", "B+-tree", "DEB tree", "clustered data", "load balancing", "spatial queries"]
abstract: |
  Range queries, retrieving all keys within a given range, is an important add-on for Distributed Hash Tables (DHTs), as they rely only on exact key matching lookup. In this paper we support range queries through a balanced tree algorithm, Decentralized Balanced Tree, that runs over any DHT system. Our algorithm is based on the B+-tree design that efficiently stores clustered data while maintaining a balanced load on hosts. The internal structure of the balanced tree is suited for range queries operations over many data distributions since it easily handles clustered data without losing performance. We analyzed, and evaluated our algorithm under a simulated environment, to show it's operation scalability for both insertions and queries. We will show that the system design imposes a fixed penalty over the DHT access cost, and thus inherits the scalability properties of the chosen underlying DHT.
bibtex: |
  @inproceedings{LopesB07,
    author    = {Nuno Lopes and Carlos Baquero},
    title     = {Implementing Range Queries with a Decentralized Balanced Tree over Distributed Hash Tables},
    booktitle = {Network-Based Information Systems, First International Conference, {NBiS} 2007},
    series    = {Lecture Notes in Computer Science},
    volume    = {4658},
    pages     = {197--206},
    publisher = {Springer},
    year      = {2007},
    doi       = {10.1007/978-3-540-74573-0_21}
  }
---

## Summary

DHTs hash keys to locate objects, which destroys key locality, so they cannot answer **range queries** ("all keys in [s, t]"), for example all WiFi access points near a location. Earlier tree structures built over generic DHTs, the Prefix Hash Tree (PHT) and the Distributed Segment Tree (DST), are sensitive to **clustered data**, which is common when data follows human geography.

- **DEB tree.** The Decentralized Balanced Tree follows the **B+-tree** design. Leaf blocks hold the data items, internal blocks hold only child references, and all leaves are at the same depth.
  - Each block holds between s/2 and s items (the root has only the upper bound) and carries the key interval it covers, plus a next-block pointer on its level, for availability during restructuring.
  - Multi-dimensional data is supported through space-filling curves, or with several trees.
- **Mapping onto any DHT.** Each block is stored under the hash of its id, the pair (level, min-limit). This id is globally unique and never has to change, so blocks never move.
- **Concurrency.** Blocks are modified with get, execute, put. The paper proposes extending put with a **logical timestamp** returned by get, so the DHT host can detect and abort a concurrent second put.
- **Costs.**
  - Insertion and removal: one top-down traversal, O(log I) block accesses for I stored items, so O(log I · log N) or O(log I) depending on the DHT's lookup cost.
  - Insertion drops to O(1) DHT requests when clients **cache internal blocks**. A stale cache entry is detected, not harmful, and caches are refreshed passively.
  - Range queries: locating the first leaf costs O(log I). The number of leaf gets depends on the **number of matching items**, not the size of the range. Fetching the blocks of each level in parallel brings latency down to the tree height.
- **Simulation.** 2^16 points were inserted, uniformly or in five power-law clusters, with block sizes of 64, 256 and 1024 items, 50 runs each.
  - Block occupancy (50–100% of capacity) has nearly identical distributions for uniform and clustered data.
  - Larger blocks need fewer DHT gets per query and return more items per get.

## Cite this paper for

- **Range queries over an unmodified DHT** with a B+-tree-like structure (the DEB tree), as an alternative to PHT and DST.
- **Insensitivity to clustered data**: the same storage balance for uniform and power-law clustered keys.
- **Query cost proportional to the result size** rather than the range size, and O(1) DHT requests per insertion with client-side caching of internal blocks.

## Related papers (Carlos Baquero and co-authors)

- [What Ever Happened to Peer-to-Peer Systems?]({{ '/papers/what-ever-happened-peer-to-peer/' | relative_url }}). Communications of the ACM 2023, a retrospective column on the legacy of P2P systems.
- [Search Optimizations in Structured Peer-to-Peer Systems]({{ '/papers/search-optimizations-structured-p2p/' | relative_url }}). WETICE 2009, also with Nuno Lopes, which uses DEB trees to balance DHT-based inverted indexes and optimize multi-keyword search.
- [Towards Peer-to-Peer Content Indexing]({{ '/papers/towards-p2p-content-indexing/' | relative_url }}). ACM OSR 2003, also with Nuno Lopes, on load balancing keyword indexes over DHTs.
