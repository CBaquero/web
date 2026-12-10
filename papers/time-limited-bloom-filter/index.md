---
layout: paper
title: "Time-limited Bloom Filter"
description: "A time-based Age-Partitioned Bloom Filter that remembers the items seen in the last T seconds under variable insertion rates, adding and retiring slices and resizing new slices to keep a target false-positive rate."
authors: ["Ana Rodrigues", "Ariel Shtul", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "Proceedings of the 38th ACM/SIGAPP Symposium on Applied Computing (SAC '23)"
venue_type: conference
firstpage: 1285
lastpage: 1288
year: 2023
pub_date: "2023/03"
publisher: "ACM"
doi: "10.1145/3555776.3577791"
pdf: /pdf/rodrigues2023-time-limited-bloom-filter-sac-authorversion.pdf
pdf_version: "Author's version (camera-ready, December 2022), posted for personal use with the ACM notice."
other_versions:
  - label: "Extended version with an experimental evaluation: arXiv:2306.06742"
    url: "https://arxiv.org/abs/2306.06742"
keywords: ["time-limited Bloom filter", "time-based sliding window", "age-partitioned Bloom filter", "APBF", "Bloom filter", "data streams", "stream processing", "duplicate detection", "expiring data", "variable insertion rate", "probabilistic data structures", "Redis module"]
abstract: |
  A Bloom Filter is a probabilistic data structure designed to check, rapidly and memory-efficiently, whether an element is present in a set. It has been vastly used in various computing areas and several variants, allowing deletions, dynamic sets and working with sliding windows, have surfaced over the years. When summarizing data streams, it becomes relevant to identify the more recent elements in the stream. However, most of the sliding window schemes consider the most recent items of a data stream without considering time as a factor. While this allows, e.g., storing the most recent 10000 elements, it does not easily translate into storing elements received in the last 60 seconds, unless the insertion rate is stable and known in advance. In this paper, we present the Time-limited Bloom Filter, a new BF-based approach that can save information of a given time period and correctly identify it as present when queried, while also being able to retire data when it becomes stale. The approach supports variable insertion rates while striving to keep a target false positive rate. We also make available a reference implementation of the data structure as a Redis module.
bibtex: |
  @inproceedings{RodriguesSBA23,
    author    = {Ana Rodrigues and Ariel Shtul and Carlos Baquero and Paulo S{\'{e}}rgio Almeida},
    title     = {Time-limited Bloom Filter},
    booktitle = {Proceedings of the 38th ACM/SIGAPP Symposium on Applied Computing, SAC 2023},
    pages     = {1285--1288},
    publisher = {{ACM}},
    year      = {2023},
    doi       = {10.1145/3555776.3577791}
  }
---

## Summary

Sliding-window Bloom filters, including [Age-Partitioned Bloom Filters]({{ '/papers/age-partitioned-bloom-filters/' | relative_url }}) (APBF), usually define the window by **count**: "the last 10,000 items". Many applications instead need a **time** window, such as "IPs seen in the last minute" or "events in the last hour", for example to detect fraud or denial-of-service attacks. A count-based window only matches a time window if the insertion rate is stable and known in advance.

The **Time-limited Bloom Filter** (a time-based APBF) adapts APBF to keep the elements inserted within a user-given **time span**, whatever the insertion rate:

- As in APBF, the filter is a sequence of slices. Insertions set bits in the first *k* slices, and the slices **shift** so that a new empty slice enters at the front. A shift is triggered when one of the first *k* slices would exceed its optimal capacity.
- Each slice records the **timestamp of its last update**. When a shift happens, slices whose timestamp is older than the time span are **retired**. The number of slices therefore **grows** when the insertion rate rises and **shrinks** back (to at least *k + l*) when it falls.
- The **size of each new slice** is computed from the recently observed insertion rate. The aim is to keep about *k + l* slices covering the time span while meeting the target **false-positive rate**.
- A query looks for *k* consecutive matching slices, as in APBF, but ignores slices outside the time span. Elements inserted within the window are always reported, so there are **no false negatives**.
- Slices *k* positions apart are never used for the same insertion, so only *k* hash functions are needed.

A reference implementation in C is available as a **Redis module**. The SAC '23 paper is a four-page short paper. The [extended arXiv version](https://arxiv.org/abs/2306.06742) adds an experimental evaluation.

## Cite this paper for

- **Time-limited (time-based) Bloom filters**: approximate membership over a **time-based sliding window** ("seen in the last T seconds") of a data stream.
- Extending **Age-Partitioned Bloom Filters** to **variable insertion rates**, with dynamic slice addition, retirement and sizing to keep a target false-positive rate.
- Expiring stale data from Bloom filters by **time** rather than by element count, with no false negatives inside the window.

## Implementations

- Reference implementation as a Redis module (C), in the [`AgePartitionedBF` branch of RedisBloom](https://github.com/RedisBloom/RedisBloom/tree/AgePartitionedBF). It provides both count-based and time-based APBF filter types.

## Related papers (Carlos Baquero and co-authors)

- [Age-Partitioned Bloom Filters]({{ '/papers/age-partitioned-bloom-filters/' | relative_url }}). arXiv 2020, the count-based structure this paper extends.
- [Scalable Bloom Filters]({{ '/papers/scalable-bloom-filters/' | relative_url }}). Information Processing Letters 2007.
