---
layout: paper
title: "Worlds of Events: Deduction with Partial Knowledge about Causality"
description: "A proof-theoretic model of what a device with only partial knowledge of causality can deduce about happens-before and concurrency between events: computability, consistency, offline deduction (refuting the folklore that unrelated events can be assumed concurrent), and bisimilarity results."
authors: ["Seyed Hossein Haeri", "Peter Van Roy", "Carlos Baquero", "Christopher Meiklejohn"]
venue: "Proceedings of the 9th Interaction and Concurrency Experience (ICE 2016)"
venue_type: conference
series: "EPTCS 223"
firstpage: 113
lastpage: 127
year: 2016
pub_date: "2016/08/10"
publisher: "Open Publishing Association"
doi: "10.4204/EPTCS.223.8"
pdf: /pdf/haeri2016-worlds-of-events-eptcs.pdf
pdf_version: "Published version (EPTCS; authors retain copyright)."
other_versions:
  - label: "arXiv:1608.03326"
    url: "https://arxiv.org/abs/1608.03326"
keywords: ["causality", "happens-before", "concurrency", "partial knowledge", "causality tracking", "proof theory", "deduction rules", "bisimilarity", "offline decision making", "strong eventual consistency", "edge devices"]
abstract: |
  Interactions between internet users are mediated by their devices and the common support infrastructure in data centres. Keeping track of causality amongst actions, that take place in this distributed system, is key to provide a seamless interaction where effects follow causes. Tracking causality in large scale interactions is difficult due to the cost of keeping large quantities of metadata; even more challenging when dealing with resource-limited devices. In this paper, we focus on keeping partial knowledge on causality and address deduction from that knowledge.

  We provide the first proof-theoretic causality modelling for distributed partial knowledge. We prove computability and consistency results. We also prove that the partial knowledge gives rise to a weaker model than classical causality. We provide rules for offline deduction about causality and refute some related folklore. We define two notions of forward and backward bisimilarity between devices, using which we prove two important results. Namely, no matter the order of addition/removal, two devices deduce similarly about causality so long as: (1) the same causal information is fed to both. (2) they start bisimilar and erase the same causal information. Thanks to our establishment of forward and backward bisimilarity, respectively, proofs of the latter two results work by simple induction on length.
bibtex: |
  @inproceedings{HaeriVBM16,
    author    = {Seyed Hossein Haeri and Peter Van Roy and Carlos Baquero and Christopher Meiklejohn},
    title     = {Worlds of Events: Deduction with Partial Knowledge about Causality},
    booktitle = {Proceedings 9th Interaction and Concurrency Experience, {ICE} 2016},
    series    = {{EPTCS}},
    volume    = {223},
    pages     = {113--127},
    year      = {2016},
    doi       = {10.4204/EPTCS.223.8}
  }
---

## Summary

Tracking causality exactly is expensive, especially with many interacting entities or resource-limited edge devices. Systems therefore often keep only **partial knowledge** of which events happened before which, for example after pruning metadata. This paper studies what can be soundly **deduced** from such partial knowledge.

- **Worlds and microcosms.** A **world of events** is the full system: a countable set of events with happens-before (a strict partial order) and concurrency. A **microcosm** models one device. It holds a finite chain of its own events plus a finite set of known *correspondences* between events (happens-before, concurrent, or "causally related" without a known direction).
- **Online deduction.** Inference rules let a device decide the relation between two events from what it knows. The rules are **computable** (quadratic in the size of the microcosm) and **consistent**. A device's verdicts are **never more accurate** than the full world's, and two devices of the same world never contradict each other.
- **Offline deduction.** A second set of rules works without new information, by **ruling out** relations, and agrees with the online rules. This refutes a common **folklore**: that two events with no known relation can safely be treated as **concurrent**. Known facts can exclude some relations without proving any, and then treating the pair as concurrent is wrong.
- **Bisimilarity.** Forward and backward bisimilarity between devices yield two results:
  - devices fed the same causal information deduce alike, regardless of **arrival order**;
  - bisimilar devices that erase the same information deduce alike, regardless of **removal order**.

  The paper relates these results to replication and to strong eventual consistency.

## Cite this paper for

- A **proof-theoretic model of partial causality knowledge** in distributed systems, with computability and consistency results.
- The result that, under partial knowledge, events with **no known relation must not be assumed concurrent**.
- **Bisimilarity** results showing that causal deductions are independent of the order in which causal information arrives or is removed.

## Related papers (Carlos Baquero and co-authors)

- [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}). Communications of the ACM 2016.
- [Scalable and Accurate Causality Tracking for Eventually Consistent Stores]({{ '/papers/dotted-version-vectors/' | relative_url }}). DAIS 2014, dotted version vectors (cited in this paper).
- [Interval Tree Clocks]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008.
