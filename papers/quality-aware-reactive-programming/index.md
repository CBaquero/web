---
layout: paper
title: "Quality-Aware Reactive Programming for the Internet of Things"
description: "Quarp, a lightweight approach to distributed reactive programming for the IoT: messages carry contexts whose quality is checked locally, so components discard inconsistent combinations (glitches, distant locations, clock skew) instead of synchronizing, which supports pipelining and tolerates message loss."
authors: ["José Proença", "Carlos Baquero"]
venue: "Fundamentals of Software Engineering (FSEN 2017)"
venue_type: conference
series: "LNCS 10522"
firstpage: 180
lastpage: 195
year: 2017
pub_date: "2017"
publisher: "Springer"
doi: "10.1007/978-3-319-68972-2_12"
pdf: /pdf/proenca2017-quarp-fsen-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, February 2017), with the Springer notice."
other_versions:
  - label: "HAL hal-01760858 (an earlier February 2017 author version, CC BY 4.0)"
    url: "https://inria.hal.science/hal-01760858v1"
keywords: ["reactive programming", "distributed reactive programming", "Internet of Things", "glitch freedom", "pipelining", "publish-subscribe", "quality attributes", "contexts", "operational semantics", "component-based systems"]
abstract: |
  The reactive paradigm recently became very popular in user-interface development: updates, such as the ones from the mouse or the network, can trigger a chain of computations organised in a dependency graph, letting the underlying engine control the scheduling of these computations. In the context of the Internet of Things, typical applications deploy components in distributed nodes and employ a publish-subscribe architecture. The paradigm for Distributed Reactive Programming marries these two concepts, treating each distributed component as a reactive computation. However, existing approaches either require expensive synchronisation mechanisms or they do not support pipelining, i.e., allowing multiple "waves" of updates to be executed in parallel. We propose Quarp (Quality-Aware Reactive Programming), a scalable and lightweight mechanism aimed at the IoT to orchestrate components triggered by updates of data-producing components or of aggregating components. This mechanism appends meta-information to messages between components capturing the context of the data, used to dynamically monitor and guarantee useful properties of the dynamic applications. These include the so-called glitch freedom, time synchronisation, and geographical proximity. We formalise Quarp using a simple operational semantics, provide concrete examples of useful instances of contexts, and situate our approach in the realm of distributed reactive programming.
bibtex: |
  @inproceedings{ProencaB17,
    author    = {Jos{\'{e}} Proen{\c{c}}a and Carlos Baquero},
    title     = {Quality-Aware Reactive Programming for the Internet of Things},
    booktitle = {Fundamentals of Software Engineering - 7th International Conference, {FSEN} 2017},
    series    = {Lecture Notes in Computer Science},
    volume    = {10522},
    pages     = {180--195},
    publisher = {Springer},
    year      = {2017},
    doi       = {10.1007/978-3-319-68972-2_12}
  }
---

## Summary

**Distributed reactive programming** treats each distributed component, such as a sensor or an aggregating service, as a reactive computation in a dependency graph. Updates flow from data sources through the graph. A key correctness property is **glitch freedom**: a component should not combine inputs that reflect different "waves" of updates from the same source. Existing distributed approaches either synchronize expensively, or do not support **pipelining**, that is, several waves of updates in flight at once. Either way they fit poorly with IoT settings, which have resource-constrained devices, mobility and unreliable links.

**Quarp** (Quality-Aware Reactive Programming) takes a lighter approach.

- **Contexts on messages.** Each value carries a **context** describing where it came from. Components combine the contexts of their inputs and compute a **quality** for the result.
- **Local checks instead of synchronization.** A component publishes a value only if its quality meets a minimum threshold. Otherwise it **discards** the inconsistent combination. Nothing waits for lost messages, so the system supports pipelining, scales to many parallel components, and does not deadlock when messages are lost.
- **Formal semantics.** Basic reactive programs and their quality-aware extension are given a simple operational semantics.
- **Generality.** Glitch freedom is one instance. The paper also models:
  - **geographical proximity**, where the inputs must come from nearby locations;
  - **relaxed glitch freedom**, which tolerates small glitches;
  - **wall-clock difference**, which bounds how far apart in time the inputs were produced.

  Instances can be combined.
- **Related work.** The paper compares Quarp with other distributed reactive approaches, such as REScala's SID-UP algorithm and DREAM.

## Cite this paper for

- **Quality-aware distributed reactive programming** for the IoT, in which messages carry contexts and components locally discard inputs that are not consistent enough.
- **Glitch freedom with pipelining** and tolerance to message loss, without global synchronization.
- Relaxed, application-defined consistency notions for reactive programs, such as **geographical proximity** and **bounded clock difference**.

## Related papers (Carlos Baquero and co-authors)

- [Transparent Cross-System Consistency]({{ '/papers/transparent-cross-system-consistency/' | relative_url }}). PaPoC 2017, on causality violations across interacting services.
- [Worlds of Events: Deduction with Partial Knowledge about Causality]({{ '/papers/worlds-of-events/' | relative_url }}). ICE 2016 (EPTCS).
