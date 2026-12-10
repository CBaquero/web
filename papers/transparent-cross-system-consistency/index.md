---
layout: paper
title: "Transparent Cross-System Consistency"
description: "Position paper on causality violations that arise when independent services (e.g., a data store and a notification service) interact, and on a transparent coordination layer that tracks cross-system dependencies with request baggage and delays deliveries instead of redesigning the systems."
authors: ["João Loff", "Daniel Porto", "Carlos Baquero", "João Garcia", "Nuno Preguiça", "Rodrigo Rodrigues"]
venue: "Proceedings of the 3rd International Workshop on Principles and Practice of Consistency for Distributed Data (PaPoC '17)"
venue_type: conference
firstpage: 1
lastpage: 4
year: 2017
pub_date: "2017/04"
publisher: "ACM"
doi: "10.1145/3064889.3064898"
pdf: /pdf/loff2017-transparent-cross-system-consistency-papoc-authorversion.pdf
pdf_version: "Author's version (revised after review, March 2017), posted for personal use with the ACM notice. Its layout differs from the published 4-page version."
keywords: ["cross-system consistency", "causal consistency", "causality violations", "microservices", "baggage", "distributed tracing", "coordination", "notifications", "fork-join", "instrumentation"]
abstract: |
  This paper discusses the motivation and the challenges for providing a systematic and transparent approach for dealing with cross-system consistency. Our high level goal is to provide a way to avoid violations of causality when multiple systems interact, while (a) avoiding the redesign of existing systems, (b) minimizing the overhead, and (c) requiring as little developer input as possible.
bibtex: |
  @inproceedings{LoffPBGPR17,
    author    = {Jo{\~{a}}o Loff and Daniel Porto and Carlos Baquero and Jo{\~{a}}o Garcia and Nuno Pregui{\c{c}}a and Rodrigo Rodrigues},
    title     = {Transparent cross-system consistency},
    booktitle = {Proceedings of the 3rd International Workshop on Principles and Practice of Consistency for Distributed Data, PaPoC@EuroSys 2017},
    pages     = {1--4},
    publisher = {{ACM}},
    year      = {2017},
    doi       = {10.1145/3064889.3064898}
  }
---

## Summary

Internet services are built from many independent systems and microservices, each with its own consistency semantics. Even if every service is strongly consistent, **causality can be violated across services**. The paper's example is a Facebook-like application: a proxy stores a new post in a data store and publishes a notification through a notification service. If the post is delayed, a user can receive the notification, follow it, and find that the post does not exist. Such anomalies are visible to users and are monitored by large Internet companies.

Fixing this with an external coordinator such as ZooKeeper has drawbacks:
- developers must spot the pitfalls, which requires understanding how the systems' consistency models interact;
- every system must be modified to use the coordinator;
- the coordinator is a serialization point that adds delays.

This position paper sets out the goals and building blocks of an alternative: a **transparent coordination layer**.

- **No changes to existing systems.** Cross-system communication APIs, such as RPC frameworks, are instrumented to attach and check metadata, rather than redesigning each system.
- **Minimal coordination.** The distributed-tracing **baggage** abstraction is used to derive happens-before relations and causal histories for requests at runtime.
- **Minimal developer input.** Comparing causal histories across systems lets the layer suspect violations without developers reasoning about each system's consistency model.
- **Detection and prevention.** A training phase learns the usual dependency patterns, such as which caches normally reflect posts. Requests that match invalid patterns are delayed until their causal dependencies are met. One open question is where to delay, for example holding back the notification rather than the read, so that users do not notice the delay.

Some of the same authors later addressed this problem in [Antipode: Enforcing Cross-Service Causal Consistency in Distributed Applications](https://doi.org/10.1145/3600006.3613176) (SOSP 2023).

## Cite this paper for

- **Cross-system (cross-service) causality violations**, such as notifications delivered before the content they refer to, even when each service is strongly consistent.
- A **transparent, instrumentation-based coordination layer** that uses request **baggage** to track cross-system dependencies.
- The case against ad hoc external coordination (e.g., ZooKeeper) for enforcing consistency across microservices.

## Related papers (Carlos Baquero and co-authors)

- [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}). Communications of the ACM 2016.
- [Worlds of Events: Deduction with Partial Knowledge about Causality]({{ '/papers/worlds-of-events/' | relative_url }}). ICE 2016 (EPTCS).
