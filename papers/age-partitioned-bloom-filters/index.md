---
layout: paper
title: "Age-Partitioned Bloom Filters"
description: "A Bloom-filter-based structure for duplicate detection over a sliding window of an unbounded stream: slices age in generations, and queries look for k consecutive matching slices."
authors: ["Ariel Shtul", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "arXiv:2001.03147 [cs.DS]"
venue_type: preprint
year: 2020
pub_date: "2020/01/09"
publisher: "arXiv"
report_number: "arXiv:2001.03147"
arxiv_id: "2001.03147"
doi: "10.48550/arXiv.2001.03147"
pdf: /pdf/shtul2020-age-partitioned-bloom-filters-arxiv.pdf
pdf_version: "Authors' preprint (arXiv v1, 9 January 2020)."
other_versions:
  - label: "arXiv abstract page: arXiv:2001.03147"
    url: "https://arxiv.org/abs/2001.03147"
keywords: ["age-partitioned Bloom filter", "APBF", "Bloom filter", "sliding window", "duplicate detection", "data streams", "probabilistic data structures", "approximate membership", "blocked Bloom filter", "slack", "cache-line accesses", "SWAMP", "Cuckoo filter"]
abstract: |
  Bloom filters (BF) are widely used for approximate membership queries over a set of elements. BF variants allow removals, sets of unbounded size or querying a sliding window over an unbounded stream. However, for this last case the best current approaches are dictionary based (e.g., based on Cuckoo Filters or TinyTable), and it may seem that BF-based approaches will never be competitive to dictionary-based ones. In this paper we present Age-Partitioned Bloom Filters, a BF-based approach for duplicate detection in sliding windows that not only is competitive in time-complexity, but has better space usage than current dictionary-based approaches (e.g., SWAMP), at the cost of some moderate slack. APBFs retain the BF simplicity, unlike dictionary-based approaches, important for hardware-based implementations, and can integrate known improvements such as double hashing or blocking. We present an Age-Partitioned Blocked Bloom Filter variant which can operate with 2–3 cache-line accesses per insertion and around 2–4 per query, even for high accuracy filters.
bibtex: |
  @misc{ShtulBA20,
    author        = {Ariel Shtul and Carlos Baquero and Paulo S{\'{e}}rgio Almeida},
    title         = {Age-Partitioned Bloom Filters},
    year          = {2020},
    eprint        = {2001.03147},
    archivePrefix = {arXiv},
    primaryClass  = {cs.DS},
    doi           = {10.48550/arXiv.2001.03147}
  }
---

## Summary

Many applications need to ask "have I seen this item **recently**?" over an unbounded stream: duplicate detection, approximate caches, click-fraud detection, or cyberattack mitigation. A plain Bloom filter fills up and cannot forget, so stream-oriented approaches restrict queries to a **sliding window** of the most recent items. The most space-efficient solutions were **dictionary-based** (for example SWAMP, or designs based on Cuckoo filters or TinyTable). Simple Bloom-filter-based alternatives, such as double-buffering an active and a warm-up filter, wasted space.

An **Age-Partitioned Bloom Filter (APBF)** keeps a Bloom filter's simplicity while forgetting old items:

- The filter is a sequence of **k + l bit-array slices**, each with its own hash function. An insertion sets one bit in each of the **first k slices**.
- Insertions are grouped into **generations** of *g* items. After each generation the slices **age**: a fresh, empty slice enters at the front and the oldest is discarded. In practice this is a circular buffer, with the shift done by zeroing one slice.
- A query reports an item as present if it finds matching bits in **k consecutive slices** anywhere in the sequence. Recent items have their k slices intact; items older than the window have had theirs shifted out.
- The parameters *k* and *l* are chosen together to match the false-positive rate of a classic filter. They trade space, number of memory accesses and **slack**, the elements that have just left the window but may still be reported.

The paper also proposes **probability-weighted slack**, a refinement of the slack metric for sliding-window filters, and reviews and classifies earlier sliding-window approaches. APBF can use standard Bloom-filter improvements such as double hashing. The **blocked variant (APBBF)** needs about **2–3 cache-line accesses per insertion and 2–4 per query**, even for high-accuracy filters. With moderate slack, APBFs use **less space than dictionary-based approaches such as SWAMP** at competitive time cost, and their simplicity suits hardware implementations.

## Cite this paper for

- **Age-Partitioned Bloom Filters (APBF)**: Bloom-filter-based **duplicate detection over sliding windows** of unbounded streams.
- Making Bloom filters **forget old items** by ageing slices in generations and querying for k consecutive matches.
- A BF-based sliding-window filter that is **more space-efficient than dictionary-based approaches** (SWAMP, Cuckoo-filter-based) at the cost of moderate slack.
- **Probability-weighted slack**, a metric for sliding-window approximate membership filters.

## Use in practice

- **Decred (dcrd)**: the reference full node of the Decred cryptocurrency includes an [APBF module](https://github.com/decred/dcrd/tree/master/container/apbf) that cites this paper. The node uses it to track addresses known by peers, recently confirmed transactions and rejected transactions. The [dcrd 1.7.0 release notes](https://github.com/decred/dcrd/blob/master/docs/release-notes/release-notes-1.7.0.md) report that tracking addresses known by 125 peers went from about 200 MiB to about 5 MiB of memory.
- **CrowdStrike**: [CrowdStrike/apbf](https://github.com/CrowdStrike/apbf) is an open-source Go package implementing APBF, citing this paper.
- Other open-source implementations include [ajalab/apbf](https://github.com/ajalab/apbf) (Rust) and [python-persistent-apbf](https://github.com/ananthdurai/python-persistent-apbf) (Python, with S3 snapshots).

## Related papers (Carlos Baquero and co-authors)

- [Probabilistic Causal Contexts for Scalable CRDTs]({{ '/papers/probabilistic-causal-contexts/' | relative_url }}). PaPoC 2023, which uses Age-Partitioned Bloom Filters as CRDT causal contexts.
- [Scalable Bloom Filters]({{ '/papers/scalable-bloom-filters/' | relative_url }}). Information Processing Letters 2007.
- [Time-limited Bloom Filter]({{ '/papers/time-limited-bloom-filter/' | relative_url }}). Rodrigues, Shtul, Baquero, Almeida. ACM SAC 2023, a follow-up for time-based windows.
