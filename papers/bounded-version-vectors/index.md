---
layout: paper
title: "Bounded Version Vectors"
description: "The first bounded mechanism for data causality tracking among replicas with local updates and pairwise synchronization: integer counters in version vectors are replaced by bounded stamps over a finite symbol set, compared locally without a global order and reused via garbage collection; also clarifies why Charron-Bost's minimality result for vector clocks does not apply to version vectors."
authors: ["José Bacelar Almeida", "Paulo Sérgio Almeida", "Carlos Baquero"]
venue: "Distributed Computing (DISC 2004)"
venue_type: conference
series: "LNCS 3274"
firstpage: 102
lastpage: 116
year: 2004
pub_date: "2004"
publisher: "Springer"
doi: "10.1007/978-3-540-30186-8_8"
pdf: /pdf/almeida2004-bounded-version-vectors-disc-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, July 2004), with the Springer notice."
keywords: ["version vectors", "bounded version vectors", "bounded stamps", "causality tracking", "data causality", "optimistic replication", "vector clocks", "mutual inconsistency detection", "symbol reuse", "garbage collection"]
abstract: |
  Version vectors play a central role in update tracking under optimistic distributed systems, allowing the detection of obsolete or inconsistent versions of replicated data. Version vectors do not have a bounded representation; they are based on integer counters that grow indefinitely as updates occur. Existing approaches to this problem are scarce; the mechanisms proposed are either unbounded or operate only under specific settings. This paper examines version vectors as a mechanism for data causality tracking and clarifies their role with respect to vector clocks. Then, it introduces bounded stamps and proves them to be a correct alternative to integer counters in version vectors. The resulting mechanism, bounded version vectors, represents the first bounded solution to data causality tracking between replicas subject to local updates and pairwise symmetrical synchronization.
bibtex: |
  @inproceedings{AlmeidaAB04,
    author    = {Jos{\'{e}} Bacelar Almeida and Paulo S{\'{e}}rgio Almeida and Carlos Baquero},
    title     = {Bounded Version Vectors},
    booktitle = {Distributed Computing, 18th International Conference, {DISC} 2004},
    series    = {Lecture Notes in Computer Science},
    volume    = {3274},
    pages     = {102--116},
    publisher = {Springer},
    year      = {2004},
    doi       = {10.1007/978-3-540-30186-8_8}
  }
---

## Summary

**Version vectors** detect whether one replica's data is obsolete or whether two replicas have diverged, under optimistic replication. They use **integer counters that grow without bound**. A bounded alternative had been overlooked, partly because version vectors are often confused with **vector clocks**, which have the same representation. Charron-Bost's result that vector clocks are the most concise characterization of causality among process events seemed to rule out bounded schemes.

This paper shows that a bounded solution exists.

- **Data causality, not process causality.** The paper separates version vectors, which track causality between replica *data* states, from vector clocks, which track causality among process *events*. With a limited number of replicas and their possible configurations, **the minimality result does not carry over** to version vectors.
- **Bounded stamps.** The problem reduces to one slice of the version vector, a single source of updates. For N replicas, the integer counter is replaced by a **stamp** of N rows with at most N symbols each, drawn from a **finite set** of symbols. Two stamps are compared by a local operation, with **no global order** on the symbols.
- **Symbol reuse.** Boundedness requires reusing symbols. A **garbage-collection** mechanism makes this safe, and it makes progress even if any number of replicas stop taking part in exchanges.
- **Correctness.** Bounded stamps are proved correct through an auxiliary unbounded model, counter-mode principal vectors, which shows that comparisons can be computed from local information alone.
- **Result.** **Bounded version vectors** replace the counters with bounded stamps. They are the **first bounded mechanism** for detecting obsolescence and mutual inconsistency between replicas subject to local updates and pairwise symmetric synchronization.

## Cite this paper for

- The **first bounded alternative to version vectors** for data causality tracking (bounded stamps).
- The distinction between **version vectors and vector clocks**, and why Charron-Bost's minimality result does not apply to version vectors.
- **Symbol reuse with distributed garbage collection** as a building block for bounded distributed mechanisms.

## Related papers (Carlos Baquero and co-authors)

- [Version Stamps — Decentralized Version Vectors]({{ '/papers/version-stamps/' | relative_url }}). ICDCS 2002, the predecessor with fork/join identities.
- [Interval Tree Clocks: A Logical Clock for Dynamic Systems]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008.
- [Dotted Version Vectors]({{ '/papers/dotted-version-vectors/' | relative_url }}). Scalable and accurate causality tracking for eventually consistent stores, DAIS 2014.
- [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}). Communications of the ACM, 2016.
