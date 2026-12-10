---
layout: paper
title: "Causality is Graphically Simple"
description: "A tutorial on causality tracking in distributed systems: causal histories, vector clocks, dotted vector clocks, version vectors, dotted version vectors, identity problems and Interval Tree Clocks, all presented through a new graphical notation that shows each mechanism as an optimized representation of causal histories. An extended version of 'Why Logical Clocks are Easy'."
authors: ["Carlos Baquero"]
venue: "arXiv:2012.09086 [cs.DC]"
venue_type: preprint
year: 2020
pub_date: "2020/12/16"
publisher: "arXiv"
doi: "10.48550/arXiv.2012.09086"
pdf: /pdf/baquero2020-causality-graphically-simple-arxiv.pdf
pdf_version: "Author's preprint (arXiv v1, 16 December 2020)."
other_versions:
  - label: "arXiv abstract page: arXiv:2012.09086"
    url: "https://arxiv.org/abs/2012.09086"
keywords: ["causality", "happened-before", "causal histories", "vector clocks", "version vectors", "dotted version vectors", "Interval Tree Clocks", "Lamport clocks", "logical clocks", "graphical notation", "tutorial"]
abstract: |
  Events in distributed systems include sending or receiving messages, or changing some state in a node. Not all events are related, but some events can cause and influence how other, later events, occur. For instance, a reply to a received mail message is influenced by that message, and maybe by other prior messages also received. This article brings an introduction to classic causality tracking mechanisms and covers some more recent developments. The presentation is supported by a new graphical notation that allows an intuitive interpretation of the causality relations described.
bibtex: |
  @misc{Baquero20,
    author        = {Carlos Baquero},
    title         = {Causality is Graphically Simple},
    year          = {2020},
    eprint        = {2012.09086},
    archivePrefix = {arXiv},
    primaryClass  = {cs.DC},
    doi           = {10.48550/arXiv.2012.09086}
  }
---

## Summary

A 19-page tutorial on tracking **causality** (Lamport's happened-before relation) in distributed systems. It starts by separating **internal causality**, which the system can observe, from **external causality**, which it cannot. The whole presentation rests on one idea: the common mechanisms are **optimized encodings of causal histories**. It is a modified and extended version of [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}) (Communications of the ACM, 2016), written as part of the author's agregação (habilitation) documentation at Universidade do Minho.

The topics, in order:

- **Causal histories.** Sets of uniquely named events, merged by union. x happened before y iff H_x ⊂ H_y, or simply x ∈ H_y when the last event is distinguished.
- **Vector clocks**, which keep only the most recent event per node, and **dotted vector clocks**, which store the last event (the *dot*) apart from the vector.
- **Version vectors**, which track only the events that create new versions of replicated data.
- **Dotted version vectors.** Vectors need one entry per source of concurrency, which does not scale to millions of clients. Because unique names need not be created locally, servers can name client updates instead, keeping the vectors server-sized.
- **Identity problems.** Each node needs exclusive access to an identity. In the graphical notation, each node controls its own column and may add events only there. Sharing identities can lose concurrency detection.
- **Interval Tree Clocks.** Replicas are created by forking a seed that initially owns the whole identity space, and identities are merged again on joins, so the number of replicas can change dynamically.
- **Lamport clocks**, revisited as a total order consistent with causality.

The paper's **graphical notation** lets readers see vectors, dots and identity partitions directly. It closes with two questions to ask of any causality tracking mechanism: which events need tracking, and how does the mechanism map back to a simple causal history?

## Cite this paper for

- An accessible **tutorial on causality tracking**, from causal histories to vector clocks, version vectors, dotted version vectors and Interval Tree Clocks.
- Viewing vector clocks and version vectors as **optimized representations of causal histories**.
- A **graphical notation** for causality and identity management in logical clocks.

## Related papers (Carlos Baquero and co-authors)

- [Improving Causality Logging in Mobile Computing Networks]({{ '/papers/improving-causality-logging-mobile-networks/' | relative_url }}). ACM MC2R 1998, which treats mobile causality logging as compressed causal histories.
- [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}). Communications of the ACM, 2016, the shorter article this extends.
- [Dotted Version Vectors]({{ '/papers/dotted-version-vectors/' | relative_url }}). DAIS 2014.
- [Interval Tree Clocks: A Logical Clock for Dynamic Systems]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008.
- [Version Stamps — Decentralized Version Vectors]({{ '/papers/version-stamps/' | relative_url }}). ICDCS 2002.
