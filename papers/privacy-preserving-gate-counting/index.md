---
layout: paper
title: "Privacy Preserving Gate Counting with Collaborative Bluetooth Scanners"
description: "Counting unique Bluetooth devices across many collaborating gate counters without storing MAC addresses: a benchmark of probabilistic counting structures (Bloom and Scalable Bloom Filters, LogLog, HyperLogLog, Linear Counting, RIA-LC and RIA-DC sketches) on accuracy, size and mergeability, with recommendations per scenario."
authors: ["Nelson Gonçalves", "Rui José", "Carlos Baquero"]
venue: "On the Move to Meaningful Internet Systems: OTM 2011 Workshops"
venue_type: conference
series: "LNCS 7046"
firstpage: 534
lastpage: 543
year: 2011
pub_date: "2011"
publisher: "Springer"
doi: "10.1007/978-3-642-25126-9_65"
pdf: /pdf/goncalves2011-privacy-gate-counting-otmw-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, August 2011), with the Springer notice."
keywords: ["privacy", "gate counting", "Bluetooth", "urban sensing", "cardinality estimation", "Bloom filters", "Scalable Bloom Filters", "HyperLogLog", "LogLog", "Linear Counting", "hash sketches", "distinct counting"]
abstract: |
  Due to its pervasiveness and communication capabilities, Bluetooth can be used as an infrastructure for several situated interaction and massive sensing scenarios. This paper shows how Bluetooth scanning can be used in gate counting scenarios, where the main goal is to provide an accurate count for the number of unique devices sighted. To this end, we present an analysis of several stochastic counting techniques that not only provide an accurate count for the number of unique devices, but offer privacy guarantees as well.
bibtex: |
  @inproceedings{GoncalvesJB11,
    author    = {Nelson Gon{\c{c}}alves and Rui Jos{\'{e}} and Carlos Baquero},
    title     = {Privacy Preserving Gate Counting with Collaborative Bluetooth Scanners},
    booktitle = {On the Move to Meaningful Internet Systems: {OTM} 2011 Workshops},
    series    = {Lecture Notes in Computer Science},
    volume    = {7046},
    pages     = {534--543},
    publisher = {Springer},
    year      = {2011},
    doi       = {10.1007/978-3-642-25126-9_65}
  }
---

## Summary

Many Bluetooth scanners already operate in cities, for example for proximity marketing. Together they could count **unique visitors** passing virtual "gates", to measure flows of people. Storing the MAC addresses they see would turn them into a tracking system. This paper studies **privacy-preserving gate counting**, in which each scanner keeps only a **probabilistic summary** of the devices it has seen, never the addresses themselves.

- **Requirements.**
  - Count distinct devices, ignoring repeated sightings and persistent devices.
  - Answer questions over time windows, such as "how many different people in the last 24 hours".
  - **Merge** counters across gates and periods without double counting.
- **Techniques compared** (benchmark implemented in Python):
  - standard and **Scalable Bloom Filters**;
  - **LogLog** and **HyperLogLog** sketches;
  - **Linear Counting**;
  - the RIA-LC and RIA-DC sketches from robust in-network aggregation.
- **Criteria.** Accuracy, size (bits per element), and **aggregation**: merging by bitwise OR or by max.
  - Scalable Bloom Filters and RIA-DC sketches do not merge reliably.
  - The other structures merge only when they share the same parameters and hash functions.
- **Findings.**
  - Bloom filters are accurate but the most expensive in memory and processing time.
  - LogLog and HyperLogLog are inaccurate at small cardinalities but the most compact above about 10,000 elements. HyperLogLog is the more accurate of the two.
  - Linear Counting and RIA-LC are accurate at all sizes with small memory, and are recommended for the most common case: accurate aggregate counts with some low-cardinality counters.
  - Scalable Bloom Filters suit cases with no known upper bound.
  - Every technique uses less space than storing the 48-bit MAC addresses.

The follow-up [Collaborative and Privacy-Aware Sensing for Observing Urban Movement Patterns]({{ '/papers/privacy-aware-sensing-urban-movement/' | relative_url }}) (DPM 2013) goes beyond counting, to the order of visits between locations.

## Cite this paper for

- **Privacy-preserving gate counting** of unique Bluetooth devices across collaborating scanners using probabilistic summaries.
- A comparison of **distinct-counting structures** (Bloom filters, Scalable Bloom Filters, LogLog, HyperLogLog, Linear Counting, RIA sketches) by accuracy, size and **mergeability**.

## Related papers (Carlos Baquero and co-authors)

- [Collaborative and Privacy-Aware Sensing for Observing Urban Movement Patterns]({{ '/papers/privacy-aware-sensing-urban-movement/' | relative_url }}). DPM 2013.
- [Scalable Bloom Filters]({{ '/papers/scalable-bloom-filters/' | relative_url }}). Information Processing Letters, 2007.
