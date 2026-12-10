---
layout: paper
title: "Concise Server-Wide Causality Management for Eventually Consistent Data Stores"
description: "Server-wide (node) logical clocks for Dynamo-style key-value stores: Bitmapped Version Vectors per node plus a compact per-key Dotted Causal Container, giving lightweight anti-entropy without Merkle trees, tiny per-key metadata and accurate deletes."
authors: ["Ricardo Gonçalves", "Paulo Sérgio Almeida", "Carlos Baquero", "Victor Fonte"]
venue: "Distributed Applications and Interoperable Systems (DAIS 2015)"
venue_type: conference
series: "Lecture Notes in Computer Science, vol. 9038"
firstpage: 66
lastpage: 79
year: 2015
pub_date: "2015/06"
publisher: "Springer"
doi: "10.1007/978-3-319-19129-4_6"
pdf: /pdf/goncalves2015-server-wide-causality-dais-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, April 2015), with the Springer notice linking to the final authenticated version."
keywords: ["server-wide clocks", "node logical clocks", "bitmapped version vectors", "dotted causal container", "dotted version vectors", "causality tracking", "logical clocks", "anti-entropy", "Merkle trees", "key-value stores", "eventual consistency", "Dynamo", "distributed deletes", "causality metadata"]
abstract: |
  Large scale distributed data stores rely on optimistic replication to scale and remain highly available in the face of network partitions. Managing data without coordination results in eventually consistent data stores that allow for concurrent data updates. These systems often use anti-entropy mechanisms (like Merkle Trees) to detect and repair divergent data versions across nodes. However, in practice hash-based data structures are too expensive for large amounts of data and create too many false conflicts. Another aspect of eventual consistency is detecting write conflicts. Logical clocks are often used to track data causality, necessary to detect causally concurrent writes on the same key. However, there is a non-negligible metadata overhead per key, which also keeps growing with time, proportional with the node churn rate. Another challenge is deleting keys while respecting causality: while the values can be deleted, per-key metadata cannot be permanently removed without coordination. We introduce a new causality management framework for eventually consistent data stores, that leverages node logical clocks (Bitmapped Version Vectors) and a new key logical clock (Dotted Causal Container) to provides advantages on multiple fronts: 1) a new efficient and lightweight anti-entropy mechanism; 2) greatly reduced per-key causality metadata size; 3) accurate key deletes without permanent metadata.
bibtex: |
  @inproceedings{GoncalvesABF15,
    author    = {Ricardo Gon{\c{c}}alves and Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Victor Fonte},
    title     = {Concise Server-Wide Causality Management for Eventually Consistent Data Stores},
    booktitle = {Distributed Applications and Interoperable Systems - 15th {IFIP} {WG} 6.1 International Conference, {DAIS} 2015},
    series    = {Lecture Notes in Computer Science},
    volume    = {9038},
    pages     = {66--79},
    publisher = {Springer},
    year      = {2015},
    doi       = {10.1007/978-3-319-19129-4_6}
  }
---

## Summary

Dynamo-style key-value stores (Dynamo, Riak, Cassandra) keep a logical clock **per key** to detect concurrent writes, for example version vectors or [Dotted Version Vectors]({{ '/papers/dotted-version-vectors/' | relative_url }}). They use **Merkle trees** for **anti-entropy**, periodically comparing replicas to find and repair divergent keys. This has three costs:

- per-key causality metadata is significant for small values, and grows with entries for retired nodes;
- Merkle trees are expensive to maintain and exchange, and coarse leaves give many false positives;
- deleting a key while respecting causality forces the store to keep per-key metadata (tombstones), or risk the key reappearing or a re-created key being overwritten by an older version.

The paper moves most causality information from keys to **servers**:

- **Node logical clock: the Bitmapped Version Vector (BVV).** Each node keeps one clock summarizing every write (dot) it has stored, now or in the past. Dots are **globally unique**, generated per node rather than per key. For each peer, the clock stores a contiguous base counter plus a **bitmap** of the dots seen beyond it.
- **Key logical clock: the Dotted Causal Container (DCC).** Each key stores its concurrent versions, each tagged with its dot, plus a causal context. The context is **stripped** of everything the node clock already covers and **filled** back when needed, so in the common case a key carries only one dot per concurrent version.
- **Anti-entropy without Merkle trees.** Peers compare node-clock entries to find exactly which dots the other is missing. A per-node **key log**, indexed by dot counter, maps those dots to keys, and only the missing key versions are sent.
- **Accurate deletes.** Since counters come from the node clock and are monotonic, a deleted key's metadata can be removed. Neither a missed delete nor a re-created key can be confused with an older version.

In a micro-benchmark (40,000 keys, 3 replicas, 10,000 writes with 10% of replication messages lost), the anti-entropy metadata exchanged was orders of magnitude smaller than with any of the Merkle-tree configurations tested. The average per-key causality metadata was also significantly smaller.

## Cite this paper for

- **Server-wide (node-wide) logical clocks** for eventually consistent key-value stores, with **globally unique dots**.
- **Bitmapped Version Vectors** and the **Dotted Causal Container**, with causal-context strip and fill.
- **Anti-entropy based on node clocks** instead of Merkle trees.
- **Causally accurate key deletion** without permanent per-key metadata, and per-key clocks bounded by the active replica nodes.

## Implementations

- [ServerWideClocks](https://github.com/ricardobcl/ServerWideClocks), an Erlang library of the node and key clocks, by the first author.
- [DottedDB](https://github.com/ricardobcl/DottedDB), a prototype Dynamo-style distributed key-value store in Erlang that uses Server Wide Clocks as its causality mechanism.

## Related papers (Carlos Baquero and co-authors)

- [Dotted Version Vectors]({{ '/papers/dotted-version-vectors/' | relative_url }}). DAIS 2014, the per-key mechanism this work builds on.
- [DottedDB: Anti-Entropy without Merkle Trees, Deletes without Tombstones]({{ '/papers/dotteddb/' | relative_url }}). SRDS 2017, the follow-up describing the DottedDB store.
- [Interval Tree Clocks]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008.
- [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}). CACM 2016.
