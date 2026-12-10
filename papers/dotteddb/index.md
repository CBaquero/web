---
layout: paper
title: "DottedDB: Anti-Entropy without Merkle Trees, Deletes without Tombstones"
description: "DottedDB, a Dynamo-like key-value store built on node-wide dot-based clocks (NDC): one id-counter pair of causality metadata per key, distributed deletes without tombstones, and anti-entropy without Merkle trees, evaluated against an otherwise identical Merkle-tree store."
authors: ["Ricardo Gonçalves", "Paulo Sérgio Almeida", "Carlos Baquero", "Vitor Fonte"]
venue: "2017 IEEE 36th Symposium on Reliable Distributed Systems (SRDS)"
venue_type: conference
firstpage: 194
lastpage: 203
year: 2017
pub_date: "2017/09"
publisher: "IEEE"
doi: "10.1109/SRDS.2017.28"
pdf: /pdf/goncalves2017-dotteddb-srds-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, July 2017), with the IEEE copyright notice."
keywords: ["DottedDB", "anti-entropy", "Merkle trees", "tombstones", "distributed deletes", "node-wide clocks", "dotted version vectors", "causality tracking", "logical clocks", "key-value stores", "Dynamo", "Riak Core", "eventual consistency", "consistent hashing", "partial replication"]
abstract: |
  To achieve high availability in the face of network partitions, many distributed databases adopt eventual consistency, allow temporary conflicts due to concurrent writes, and use some form of per-key logical clock to detect and resolve such conflicts. Furthermore, nodes synchronize periodically to ensure replica convergence in a process called anti-entropy, normally using Merkle Trees. We present the design of DottedDB, a Dynamo-like key-value store, which uses a novel node-wide logical clock framework, overcoming three fundamental limitations of the state of the art: (1) minimize the metadata per key necessary to track causality, avoiding its growth even in the face of node churn; (2) correctly and durably delete keys, with no need for tombstones; (3) offer a lightweight anti-entropy mechanism to converge replicated data, avoiding the need for Merkle Trees. We evaluate DottedDB against MerkleDB, an otherwise identical database, but using per-key logical clocks and Merkle Trees for anti-entropy, to precisely measure the impact of the novel approach. Results show that: causality metadata per object always converges rapidly to only one id-counter pair; distributed deletes are correctly achieved without global coordination and with constant metadata; divergent nodes are synchronized faster, with less memory-footprint and with less communication overhead than using Merkle Trees.
bibtex: |
  @inproceedings{GoncalvesABF17,
    author    = {Ricardo Gon{\c{c}}alves and Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Vitor Fonte},
    title     = {{DottedDB}: Anti-Entropy without Merkle Trees, Deletes without Tombstones},
    booktitle = {36th {IEEE} Symposium on Reliable Distributed Systems, {SRDS} 2017},
    pages     = {194--203},
    publisher = {{IEEE} Computer Society},
    year      = {2017},
    doi       = {10.1109/SRDS.2017.28}
  }
---

## Summary

Dynamo-style key-value stores such as Riak and Cassandra combine **consistent hashing** for data placement, **per-key logical clocks** (or timestamps) for detecting conflicts, and **Merkle trees** for **anti-entropy** between replicas. The paper argues that this combination is inefficient:

- per-key causality metadata grows, especially under node churn;
- deleting keys safely needs tombstones;
- Merkle trees work well when changes have spatial locality, but consistent hashing scatters keys and destroys that locality, so trees either exchange a lot of metadata or detect divergence slowly.

The paper presents the **Node-wide Dot-based Clocks (NDC) framework**, which develops the [server-wide causality management]({{ '/papers/concise-server-wide-causality-management/' | relative_url }}) approach. Causal information from every object's clock is summarized into, and over time migrated to, a **node logical clock**. As a result:

- the causality metadata per object **converges quickly to a single id-counter pair**;
- keys can be **deleted durably without tombstones** or global coordination;
- replicas synchronize with a **lightweight anti-entropy protocol driven by the node clocks**, with no Merkle trees.

**DottedDB** is an open-source Dynamo-like store in Erlang (on Riak Core) that implements NDC. For a controlled comparison, the authors built **MerkleDB**, an otherwise identical store that uses per-key Dotted Version Vectors and Merkle trees, as in Riak 2.0 and later. In experiments with varying replication-message loss and synchronization intervals:

- DottedDB used considerably less anti-entropy network metadata.
- It propagated updates much faster. With all replication left to anti-entropy and short sync intervals, it replicated 99% of updates in under 20 seconds, while MerkleDB took 20 times longer.
- With fast synchronization, it had 33% lower average client latency and 86% lower 99th-percentile latency than the fastest MerkleDB configuration.

Unlike Merkle trees, where bandwidth and repair latency trade off against each other, frequent NDC synchronization improves both. The paper concludes that consistent hashing and Merkle trees should not be used together.

## Cite this paper for

- **Anti-entropy without Merkle trees**, based on node-wide logical clocks, and the argument that **consistent hashing and Merkle trees are a poor combination**.
- **Distributed deletes without tombstones** in eventually consistent key-value stores.
- **Node-wide dot-based clocks (NDC)**, keeping per-object causality metadata at **one id-counter pair**, even under node churn.
- An experimental comparison of **node-clock anti-entropy with Merkle-tree anti-entropy** in a Dynamo-style store.

## Implementations

- [DottedDB](https://github.com/ricardobcl/DottedDB), the open-source Erlang implementation described in the paper, and [MerkleDB](https://github.com/ricardobcl/MerkleDB), the Merkle-tree baseline used in the evaluation.
- [ServerWideClocks](https://github.com/ricardobcl/ServerWideClocks), the underlying clock library, in Erlang.

## Related papers (Carlos Baquero and co-authors)

- [Concise Server-Wide Causality Management for Eventually Consistent Data Stores]({{ '/papers/concise-server-wide-causality-management/' | relative_url }}). DAIS 2015, the framework's first presentation.
- [Dotted Version Vectors]({{ '/papers/dotted-version-vectors/' | relative_url }}). DAIS 2014, the per-key clocks used by Riak and by the MerkleDB baseline.
- [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}). CACM 2016.
