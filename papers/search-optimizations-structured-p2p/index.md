---
layout: paper
title: "Search Optimizations in Structured Peer-to-Peer Systems"
description: "Term-partitioned inverted indexes over DHTs suffer storage and network hot spots, because keyword occurrence sets follow a power law and one huge set lands on one host. The paper stores each keyword's occurrence set as a DEB tree (a decentralized B+-tree of bounded-size blocks) and answers multi-keyword AND queries by incremental parallel tree traversal with early pruning and smallest-set-first term reordering, which spreads query load far more evenly across hosts."
authors: ["Nuno Lopes", "Carlos Baquero"]
venue: "2009 18th IEEE International Workshops on Enabling Technologies: Infrastructures for Collaborative Enterprises (WETICE)"
venue_type: conference
firstpage: 111
lastpage: 115
year: 2009
pub_date: "2009/06"
publisher: "IEEE"
doi: "10.1109/WETICE.2009.38"
pdf: /pdf/lopes2009-search-optimizations-p2p-wetice-authorversion.pdf
pdf_version: "Authors' accepted manuscript (final version of April 2009), with the IEEE notice. Its text matches the published paper."
keywords: ["peer-to-peer", "distributed hash tables", "inverted index", "keyword search", "load balancing", "hot spots", "DEB tree", "B+-tree", "set intersection", "query optimization"]
abstract: |
  DHT systems are structured overlay networks capable of using P2P resources as a scalable platform for very large data storage applications. However, their efficiency expects a level of uniformity in the association of data to index keys that is often not present in inverted indexes. Index data tends to follow non-uniform distributions, often power law distributions, creating intense local storage hotspots and network bottlenecks on specific hosts. Current techniques like caching cannot, alone, cope with this issue.

  We propose a distributed data structure based on a decentralized balanced tree to balance storage data and network load more uniformly across hosts. The results show that the data structure is capable of balancing resources, in particular when performing multiple keyword searches.
bibtex: |
  @inproceedings{LopesB09,
    author    = {Nuno Lopes and Carlos Baquero},
    title     = {Search Optimizations in Structured Peer-to-Peer Systems},
    booktitle = {18th {IEEE} International Workshops on Enabling Technologies: Infrastructures for Collaborative Enterprises, {WETICE} 2009},
    pages     = {111--115},
    publisher = {{IEEE} Computer Society},
    year      = {2009},
    doi       = {10.1109/WETICE.2009.38}
  }
---

## Summary

A **term-partitioned inverted index** over a DHT maps each keyword to its **occurrence set**, the locations of the documents that contain it. DHTs assume keys are accessed uniformly and values have similar sizes. Text breaks both assumptions: keyword frequency follows a **power law**, so the occurrence set for a word like "the" is huge and sits on a single host. This creates **storage hot spots** and the network bottlenecks that come with them. Caching helps only for reads, not inserts, and schemes that move keys between hosts cannot split a single oversized value.

- **Architecture.** There are three layers: an index layer (insert, remove, search), a tree-management layer, and the DHT's key-based routing.
- **One DEB tree per keyword.** Each occurrence set is stored as a **DEB tree**, the Decentralized Balanced Tree. It splits a large object into bounded-size blocks stored as separate DHT values, so storage load spreads automatically, unlike fixed-factor key spreading.
- **Multi-keyword AND queries.** All the query's trees are traversed in parallel, breadth first, intersecting incrementally, with two optimizations:
  - **early pruning**, inspired by adaptive set intersection, skips branches of large trees that cannot intersect the items already found in smaller trees;
  - **term reordering** visits the smallest sets first, estimating size locally from tree height, which the root block records.
- **Caching internal blocks** at clients relieves the root-block hot spot without affecting correctness, since data lives only in the leaves.
- **Evaluation.** The simulation used 1,000 hosts and 10,000 documents (3 KB on average, with a Zipf keyword distribution), and blocks of 32 items.
  - The query methods are ranked by how evenly they spread block requests: basic incremental is worst, then early pruning, then local term reordering. Global term reordering is an upper bound that real systems cannot use.
  - Caching helped only marginally, because the leaf blocks of popular keywords remain hot.
  - The paper reports that with the query optimizations, the standard deviation of network load across hosts drops by about three orders of magnitude.

## Cite this paper for

- **Storage hot spots in DHT-based inverted indexes**: power-law occurrence sets break the DHT assumptions of uniform access and value size, and neither caching nor key redistribution fixes this.
- **Balancing an inverted index over a DHT with one DEB tree per keyword**: occurrence sets split into bounded-size blocks.
- **Distributed multi-keyword intersection** by parallel tree traversal with early pruning and smallest-first term reordering.

## Related papers (Carlos Baquero and co-authors)

- [What Ever Happened to Peer-to-Peer Systems?]({{ '/papers/what-ever-happened-peer-to-peer/' | relative_url }}). Communications of the ACM 2023, a retrospective column on the legacy of P2P systems.
- [Implementing Range Queries with a Decentralized Balanced Tree over Distributed Hash Tables]({{ '/papers/range-queries-decentralized-balanced-tree-dht/' | relative_url }}). NBiS 2007, which uses the same DEB tree for range queries over DHTs.
- [Towards Peer-to-Peer Content Indexing]({{ '/papers/towards-p2p-content-indexing/' | relative_url }}). ACM OSR 2003, an earlier look at keyword hot spots in DHT indexing.
