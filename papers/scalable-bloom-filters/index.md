---
layout: paper
title: "Scalable Bloom Filters"
description: "Bloom filters that grow with the set while keeping a chosen bound on the false-positive probability."
authors: ["Paulo Sérgio Almeida", "Carlos Baquero", "Nuno Preguiça", "David Hutchison"]
venue: "Information Processing Letters"
venue_type: journal
volume: 101
issue: 6
firstpage: 255
lastpage: 261
year: 2007
pub_date: "2007/03"
publisher: "Elsevier"
doi: "10.1016/j.ipl.2006.10.007"
pdf: /pdf/almeida2007-scalable-bloom-filters-preprint.pdf
pdf_version: "Author's preprint (February 2006). The text matches the published article; only the layout differs."
keywords: ["Bloom filters", "scalable Bloom filter", "dynamic Bloom filter", "probabilistic data structures", "set membership", "false positive probability", "data structures", "randomized algorithms", "distributed systems"]
abstract: |
  Bloom filters provide space-efficient storage of sets at the cost of a probability of false positives on membership queries. The size of the filter must be defined a priori based on the number of elements to store and the desired false positive probability, being impossible to store extra elements without increasing the false positive probability. This leads typically to a conservative assumption regarding maximum set size, possibly by orders of magnitude, and a consequent space waste. This paper proposes Scalable Bloom Filters, a variant of Bloom filters that can adapt dynamically to the number of elements stored, while assuring a maximum false positive probability.
bibtex: |
  @article{AlmeidaBPH07,
    author    = {Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Nuno Pregui{\c{c}}a and David Hutchison},
    title     = {Scalable {Bloom} Filters},
    journal   = {Information Processing Letters},
    volume    = {101},
    number    = {6},
    pages     = {255--261},
    year      = {2007},
    doi       = {10.1016/j.ipl.2006.10.007}
  }
---

## Summary

A classic Bloom filter has to be sized in advance. You choose the number of elements *n* and the target false-positive probability *P*, and once more than *n* elements are inserted, the false-positive rate climbs without bound. In practice people over-provision, often by orders of magnitude, because the final set size is unknown.

A **Scalable Bloom Filter (SBF)** removes the need to know *n* in advance while still guaranteeing a maximum false-positive probability chosen up front. It is a sequence of ordinary (partitioned) Bloom filters. When the current filter reaches its target fill ratio, a new, larger filter is added. Insertions go to the newest filter, and a query checks every filter. The key idea is that each new filter gets a **tighter error probability, in geometric progression**: *P₀, P₀r, P₀r², …* with tightening ratio *0 < r < 1*. The compounded false-positive probability therefore stays bounded by *P₀ / (1 − r)*, even for an unbounded number of stages.

The paper analyses the two design parameters:

- the **growth factor *s***, which sets how much larger each new filter is. *s = 2* or *s = 4* work well, and *s = 2* keeps sizes a power of two.
- the **tightening ratio *r***. *r = 1/2* adds exactly one hash slice per stage, but *r* around *0.8–0.9* gives better average space use across a wide range of growth.

With these choices the number of stages grows only logarithmically with the set size, and space use stays close to that of a static filter dimensioned for the final size.

## Cite this paper for

- Bloom filters that **grow dynamically** or whose **set size is not known in advance** ("scalable", "growable", "expandable" or "dynamic" Bloom filters).
- Keeping a **fixed false-positive bound** while a probabilistic membership structure expands.
- The **geometric tightening of error probabilities** across a series of filters, which bounds the total error by *P₀ / (1 − r)*.
- Using **partitioned (sliced) Bloom filters**, one hash function per slice, as the building block of a growing filter.

## Use in practice

Scalable Bloom filters are widely implemented. Examples:

- **Redis** Bloom filters (RedisBloom). When a filter reaches capacity, Redis adds a sub-filter whose size is the previous one multiplied by an [expansion factor](https://redis.io/docs/latest/commands/bf.reserve/), and the [RedisBloom 2.2 release notes](https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisbloom/redisbloom-2.2-release-notes/) state that its scaling logic follows the Scalable Bloom Filters paper. [Valkey](https://valkey.io/topics/bloomfilters/) uses the same scaling model.
- **Python**: the `ScalableBloomFilter` class in [pybloom](https://github.com/jaybaird/python-bloomfilter) and its forks.

## Related papers (Carlos Baquero and co-authors)

- [Towards Peer-to-Peer Content Indexing]({{ '/papers/towards-p2p-content-indexing/' | relative_url }}). ACM OSR 2003, which uses Bloom filters for probabilistic insertion filtering in DHT keyword indexing.
- [Age-Partitioned Bloom Filters]({{ '/papers/age-partitioned-bloom-filters/' | relative_url }}). Bloom filters over sliding windows of a data stream.
- [Time-limited Bloom Filter]({{ '/papers/time-limited-bloom-filter/' | relative_url }}). Membership with time-based expiry.
- [Rateless Bloom Filters: Set Reconciliation for Divergent Replicas with Variable-Sized Elements](https://arxiv.org/abs/2510.27614).
