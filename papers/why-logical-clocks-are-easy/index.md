---
layout: paper
title: "Why Logical Clocks are Easy"
description: "A tutorial that explains vector clocks, version vectors and dotted version vectors as compact encodings of causal histories."
authors: ["Carlos Baquero", "Nuno Preguiça"]
venue: "Communications of the ACM"
venue_type: journal
volume: 59
issue: 4
firstpage: 43
lastpage: 47
year: 2016
pub_date: "2016/04"
publisher: "ACM"
doi: "10.1145/2890782"
pdf: /pdf/baquero2016-why-logical-clocks-are-easy-cacm.pdf
pdf_version: "Published version (Communications of the ACM, April 2016)."
other_versions:
  - label: "Same PDF, open access in the University of Minho repository (RepositóriUM hdl:1822/51518)"
    url: "https://hdl.handle.net/1822/51518"
  - label: "Also published in ACM Queue"
    url: "https://queue.acm.org/detail.cfm?id=2917756"
keywords: ["logical clocks", "causality", "causal histories", "happened-before", "vector clocks", "version vectors", "dotted version vectors", "dots", "potential causality", "concurrency", "distributed systems", "tutorial"]
abstract_heading: "Overview (the article has no formal abstract; written for this page)"
abstract: |
  A short practitioner article (CACM *Practice* section, developed with ACM Queue) arguing that logical clocks are easy once they are seen as optimized representations of **causal histories**, the sets of unique event names that make up an event's known past. Starting from Lamport's happened-before relation, it derives vector clocks, version vectors and dotted version vectors step by step from causal histories, and closes with two questions to ask about any causality tracking mechanism: which events need tracking, and how does the mechanism translate back to a simple causal history?
bibtex: |
  @article{BaqueroP16,
    author    = {Carlos Baquero and Nuno Pregui{\c{c}}a},
    title     = {Why Logical Clocks are Easy},
    journal   = {Communications of the ACM},
    volume    = {59},
    number    = {4},
    pages     = {43--47},
    year      = {2016},
    doi       = {10.1145/2890782}
  }
---

## Summary

Vector clocks and version vectors are often taught as arcane rules for incrementing, comparing and merging vectors. This article shows that they follow directly from a much simpler idea.

**Causal histories.** Give each event a unique name, such as node id plus a local counter. An event's causal history is the set of names of all events in its past. A new event adds its own name. Receiving a message merges histories by **set union**. Event *x* happened before *y* exactly when *x*'s history is contained in *y*'s, or, more simply, when *x*'s own name is in *y*'s history. Events are concurrent when neither history contains the other.

**Vector clocks.** A history from one node always contains a contiguous prefix of that node's events, so it is enough to keep the latest counter per node. This turns the set into a **vector**. Set inclusion becomes pointwise ≤, union becomes pointwise maximum, and a new event increments the node's own entry. Keeping track of the last event, the **dot**, allows a constant-time test.

**Version vectors.** For replicated data, only the events that update replicas need names. Concurrent versions can be kept side by side or merged into a new version. The same causal-history reasoning gives version vectors, which date from 1983, five years before vector clocks.

**Dotted version vectors.** Vectors need one entry per source of concurrency, which does not scale to millions of clients. Because a name only has to be unique, not created locally, a key-value store can let the **server** name each client write. The write is then represented by a vector of what the client had read plus a separate **dot** for the new write: a dotted version vector. Causality stays exact with vectors only as large as the number of servers.

The article argues that a simple mental image, causal histories, is the right language for understanding, comparing and designing causality tracking mechanisms.

## Cite this paper for

- An accessible **introduction to logical clocks**: happened-before, causal histories, vector clocks, version vectors and dotted version vectors.
- The view of **vector clocks and version vectors as compact encodings of causal histories**: inclusion as ≤, union as pointwise max, new event as increment.
- The **difference between vector clocks and version vectors**, and why version vectors only need to track the events that update replicas.
- The intuition behind **dots** and **dotted version vectors** for scalable causality tracking in client–server stores.

## Related papers (Carlos Baquero and co-authors)

- [Causality is Graphically Simple]({{ '/papers/causality-is-graphically-simple/' | relative_url }}). arXiv 2020, an extended tutorial version with a graphical notation.
- [Scalable and Accurate Causality Tracking for Eventually Consistent Stores]({{ '/papers/dotted-version-vectors/' | relative_url }}). DAIS 2014, the full treatment of dotted version vectors.
- [Interval Tree Clocks: A Logical Clock for Dynamic Systems]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008.
- [Worlds of Events: Deduction with Partial Knowledge about Causality]({{ '/papers/worlds-of-events/' | relative_url }}). ICE 2016 (EPTCS), on reasoning with partial causality information.
- [Causality is Graphically Simple](https://arxiv.org/abs/2012.09086).
- [Version Vectors are not Vector Clocks](https://haslab.wordpress.com/2011/07/08/version-vectors-are-not-vector-clocks/). HASLab blog post, 2011.

For a history of the ideas behind logical clocks, see the report [The Clock That Ran Away: What Became of Time, Clocks, and the Ordering of Events]({{ '/genealogies/01-time-clocks/' | relative_url }}).
