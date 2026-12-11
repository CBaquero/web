---
layout: paper
title: "Towards Peer-to-Peer Content Indexing"
description: "Word-keyed indexing over DHTs creates hot spots, because word popularity follows a Zipf distribution: DHTs balance keys, not key images. The paper proposes bubble grouping, a Chord-like ring of replicated node groups that balances index load by moving key-interval boundaries, and probabilistic insertion filtering along routing paths, using Bloom filters over recent inserts, to cap the indexing of very common words."
authors: ["Carlos Baquero", "Nuno Lopes"]
venue: "ACM SIGOPS Operating Systems Review"
venue_type: journal
volume: 37
issue: 4
firstpage: 90
lastpage: 96
year: 2003
pub_date: "2003/10"
publisher: "ACM"
doi: "10.1145/958965.958974"
pdf: /pdf/baquero2003-p2p-content-indexing-osr-authorversion.pdf
pdf_version: "Authors' version (the copy formerly on Carlos Baquero's university homepage, regenerated from its PostScript), with the ACM notice. Its text matches the published paper; the layout is more compact (5 pages rather than 7)."
keywords: ["peer-to-peer", "distributed hash tables", "content indexing", "keyword search", "load balancing", "hot spots", "Zipf distribution", "Bloom filters", "insertion filtering", "Chord"]
abstract: |
  Distributed Hash Tables are the core technology on a significant share of system designs for Peer-to-Peer information sharing. Typically, a location mechanism is provided and object identifiers act as keys in the index of object locations. When introducing a search mechanism, where single words are used as keys, the key image cardinality will be driven by the word popularity and most of the present designs will be unable to load balance the index among the nodes. We present two contributions: A design that allows participating nodes to load balance the indexing of popular keys and avoid content hot-spots on single nodes; A distributed mechanism for probabilistic filtering of popular keys (with low search relevance) that paves the way for scalable full content indexing.
bibtex: |
  @article{BaqueroL03,
    author    = {Carlos Baquero and Nuno Lopes},
    title     = {Towards Peer-to-Peer Content Indexing},
    journal   = {{ACM} SIGOPS Operating Systems Review},
    volume    = {37},
    number    = {4},
    pages     = {90--96},
    year      = {2003},
    doi       = {10.1145/958965.958974}
  }
---

## Summary

DHTs such as Chord, Pastry, CAN, Tapestry and Kademlia spread **keys** evenly over nodes. When keys are object identifiers, each key maps to a few locations, so this is enough. For **keyword search**, though, each word is a key, and its **key image** (the set of objects containing it) follows the **Zipf distribution** of word popularity. A node responsible for "mp3" or "the" becomes a **hot spot**. The paper calls this **co-domain sensitivity**, and argues that all of these DHTs suffer from it.

- **Bubble grouping.** Nodes form replicated groups called **bubbles**, of between r and 2r nodes for fault tolerance. The bubbles form a Chord-like ring over the key space.
  - Each bubble owns a key interval. A very popular key may be spread over several bubbles, so that no node's indexing load exceeds a limit.
  - Routing keeps Chord's properties: O(log k) routing tables and O(log k) hops, for a key domain of size k.
  - Load is balanced locally. Overloaded bubbles migrate state to their neighbours and shift interval boundaries, so bubbles move along the key space, which most DHTs do not allow. Bubbles split above 2r nodes and merge below r.
- **Index size.** A back-of-the-envelope estimate based on Heaps' law puts the index at about 10% of the indexed text. With a replication factor of around 20, needed for short-lived home users, the index reaches or exceeds the size of the text itself.
- **Scalable insertion filtering.** Very common words carry little search value. Each node on the insertion path applies a **probabilistic filter** using only local information: drop an insert if its key is among the last K inserts seen, tracked with a **Bloom filter**. Popular keys are thus filtered early in the route. Queries with several words should be forwarded only to the rarer keys, and periodic re-announcement handles stale entries.
- **Simulation.** Keys were drawn from English word frequencies, with 14,000 distinct keys. Unfiltered, the most popular key received **6.4%** of all insertions. Filters with K = 4 and K = 32 kept each of the most popular keys (roughly the top 1%) at about 0.1% and 0.01% of insertions respectively, against over 1% unfiltered. The K = 4 filter barely affected rare keys, while K = 32 cut more but disturbed some less common keys.

## Cite this paper for

- **Co-domain sensitivity**: DHTs balance keys but not key-image sizes, which creates hot spots for keyword indexing under Zipf-distributed word popularity.
- **Bubble grouping**: replicated node groups on a Chord-like ring that balance index load by moving key-interval boundaries.
- **Probabilistic insertion filtering** with Bloom filters along routing paths, to cap the indexing of very common keywords.

## Related papers (Carlos Baquero and co-authors)

- [What Ever Happened to Peer-to-Peer Systems?]({{ '/papers/what-ever-happened-peer-to-peer/' | relative_url }}). Communications of the ACM 2023, a retrospective column on the legacy of P2P systems.
- [Search Optimizations in Structured Peer-to-Peer Systems]({{ '/papers/search-optimizations-structured-p2p/' | relative_url }}). WETICE 2009, also with Nuno Lopes, which uses DEB trees to balance DHT-based inverted indexes and optimize multi-keyword search.
- [Implementing Range Queries with a Decentralized Balanced Tree over Distributed Hash Tables]({{ '/papers/range-queries-decentralized-balanced-tree-dht/' | relative_url }}). NBiS 2007, also with Nuno Lopes, on range queries over generic DHTs.
- [Scalable Bloom Filters]({{ '/papers/scalable-bloom-filters/' | relative_url }}). Information Processing Letters, 2007.
