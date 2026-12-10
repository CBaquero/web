---
layout: paper
title: "Making Operation-based CRDTs Operation-based"
description: "Two-page work-in-progress report that outlined pure operation-based CRDTs and tagged reliable causal broadcast, published alongside the full DAIS 2014 paper of the same title."
authors: ["Carlos Baquero", "Paulo Sérgio Almeida", "Ali Shoker"]
venue: "Proceedings of the First Workshop on Principles and Practice of Eventual Consistency (PaPEC '14)"
venue_type: conference
firstpage: 1
lastpage: 2
year: 2014
pub_date: "2014/04"
publisher: "ACM"
doi: "10.1145/2596631.2596632"
pdf: /pdf/baquero2014-making-op-based-crdts-op-based-papec-authorversion.pdf
pdf_version: "Author's version (camera-ready, April 2014), posted for personal use with the ACM notice."
keywords: ["operation-based CRDTs", "pure operation-based CRDTs", "tagged reliable causal broadcast", "causal stability", "CRDT", "eventual consistency", "add-wins set", "multi-value register"]
abstract: |
  Conflict-free Replicated Datatypes can simplify the design of predictable eventual consistency. They can be classified into state-based or operation-based. Operation-based approaches have the potential for allowing compact designs in both the sent message and the object state size, but current approaches are still far from this objective. Here we explore the design space for operation-based solutions, and we leverage the interaction with the middleware by offering a technique that delivers very compact solutions, while only broadcasting operation names and arguments.
bibtex: |
  @inproceedings{BaqueroAS14papec,
    author    = {Carlos Baquero and Paulo S{\'{e}}rgio Almeida and Ali Shoker},
    title     = {Making operation-based {CRDTs} operation-based},
    booktitle = {Proceedings of the First Workshop on Principles and Practice of Eventual Consistency, PaPEC@EuroSys 2014},
    pages     = {1--2},
    publisher = {{ACM}},
    year      = {2014},
    doi       = {10.1145/2596631.2596632}
  }
---

## Summary

This two-page work-in-progress report presents the agenda of the full paper [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}), published at DAIS 2014 in the same year. **Cite the DAIS 2014 paper** for the model and the designs.

The report argues that the usual definition of operation-based CRDTs is too permissive. It allows messages to carry extra information beyond the operation, such as the sets of unique identifiers sent when removing an element from an observed-remove set. That blurs the line with state-based CRDTs and wastes bandwidth. The listed contributions are:

- **Pure operation-based CRDTs**, whose messages carry only the operation name and its arguments;
- which datatypes can and cannot be pure over standard reliable broadcast;
- **tagged reliable causal broadcast**, an extended middleware API that exposes the causal metadata the broadcast layer already keeps;
- pure models over that API, which allow datatypes that would otherwise be impossible and give a clear description of concurrency semantics;
- a **compaction technique** that keeps replica state very small;
- compact pure op-based **add-wins sets** and Dynamo-style **multi-value registers**.

## Cite this paper for

- The earliest (April 2014) workshop presentation of **pure operation-based CRDTs** and **tagged reliable causal broadcast**. For the full treatment, cite the DAIS 2014 paper.

## Related papers (Carlos Baquero and co-authors)

- [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). DAIS 2014, the full paper.
- [Efficient State-based CRDTs by Decomposition]({{ '/papers/efficient-state-based-crdts-decomposition/' | relative_url }}). PaPEC 2014, the state-based counterpart presented at the same workshop.
- [Integration Challenges of Pure Operation-based CRDTs in Redis]({{ '/papers/pure-op-based-crdts-redis/' | relative_url }}). PMLDC 2016.
