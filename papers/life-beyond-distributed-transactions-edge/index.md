---
layout: paper
title: "Life Beyond Distributed Transactions on the Edge"
description: "Short position paper arguing that Pat Helland's 'Life beyond Distributed Transactions' model (entities as separate serialization scopes, activities for at-least-once messaging between them) fits edge/fog computing, and identifying challenges such as metadata storage on constrained devices and exactly-once delivery."
authors: ["Ali Shoker", "Ziad Kassam", "Paulo Sérgio Almeida", "Carlos Baquero"]
venue: "Proceedings of the 1st Workshop on Middleware for Edge Clouds & Cloudlets (MECC '16)"
venue_type: conference
firstpage: 1
lastpage: 3
year: 2016
pub_date: "2016/12"
publisher: "ACM"
doi: "10.1145/3017116.3022874"
pdf: /pdf/shoker2016-life-beyond-transactions-edge-mecc-draft.pdf
pdf_version: "Authors' draft (December 2016, the same file as in the INESC TEC repository), with the ACM author-version notice added. It is labelled \"[Draft of ACM paper]\" and still shows ACM template placeholders (ISBN and DOI \"10.1145/1235\"); the correct DOI is in the notice at the top."
other_versions:
  - label: "INESC TEC repository record (open access)"
    url: "https://repositorio.inesctec.pt/handle/123456789/7479"
keywords: ["edge computing", "fog computing", "Internet of Things", "scalability", "distributed transactions", "entities", "activities", "at-least-once messaging", "exactly-once delivery", "CRDT", "position paper"]
abstract: |
  Edge/Fog Computing is an extension to the Cloud Computing model, primarily proposed to pull some of the load on cloud data center towards the edge of the network, i.e., closer to the clients. Despite being a promising model, the foundations to adopt and fully exploit the edge model are yet to be clear, and thus new ideas are continuously advocated. In his paper on "Life beyond Distributed Transactions: an Apostate's Opinion", Pat Helland proposed his vision to build "almost infinite" scale future applications, demonstrating why Distributed Transactions are not very practical under scale. His approach models the applications data state as independent "entities" with separate serialization scopes, thus allowing efficient local transactions within an entity, but precluding transactions involving different entities. Accessing remote data (which is assumed rare) can be done through separate channels in a more message-oriented manner. In this paper, we recall Helland's vision in the aforementioned paper, explaining how his model fits the Edge Computing Model either regarding scalability, applications, or assumptions, and discussing the potential challenges leveraged.
bibtex: |
  @inproceedings{ShokerKAB16,
    author    = {Ali Shoker and Ziad Kassam and Paulo S{\'{e}}rgio Almeida and Carlos Baquero},
    title     = {Life Beyond Distributed Transactions on the Edge},
    booktitle = {Proceedings of the 1st Workshop on Middleware for Edge Clouds {\&} Cloudlets, MECC@Middleware 2016},
    pages     = {1--3},
    publisher = {{ACM}},
    year      = {2016},
    doi       = {10.1145/3017116.3022874}
  }
---

## Summary

Pat Helland's position paper "Life beyond Distributed Transactions: an Apostate's Opinion" argued that distributed transactions do not work at "almost infinite" scale. Applications should instead be built from **entities**, each a separate scope of transactional serializability, which communicate through **activities**. An activity is per-partner messaging state over at-least-once delivery. This short position paper argues that **Helland's model fits edge and fog computing**, and goes through his motivations, abstractions and assumptions from an edge perspective.

- **Motivations.**
  - Edge computing faces the same problems with distributed transactions at scale.
  - It follows the same trend of scaling out with many more small things, as in the Internet of Things.
- **Entities and activities at the edge.**
  - An entity can live in one edge region or cloudlet, where local transactions are efficient.
  - Activities handle messaging within and across regions and to the cloud.
  - A key challenge is the **metadata** activities must keep on storage-constrained edge devices.
- **Assumptions revisited.**
  - A **multi-layer architecture** separates a scale-aware dissemination layer from the application. Synchronization-free techniques such as CRDTs can maintain shared data across entities.
  - An edge region can be a **single serialization scope**, using consensus (e.g., Paxos) when its nodes are close.
  - **Message delivery** matters most: at-least-once delivery needs idempotent messages, and **exactly-once** delivery is costly at the edge. The paper points to [Exactly-Once Quantity Transfer]({{ '/papers/exactly-once-quantity-transfer/' | relative_url }}) as one possible approach.

The authors conclude that the model is promising as an alternative or complement for the edge, with hybrid solutions (for example, CRDTs for shared mutable data). Storage overhead and exactly-once delivery remain open challenges.

## Cite this paper for

- Applying **Helland's entities-and-activities model** ("Life beyond Distributed Transactions") to **edge/fog computing**.
- The challenges of **messaging metadata** and **exactly-once delivery** on resource-constrained edge devices.

## Related papers (Carlos Baquero and co-authors)

- [Exactly-Once Quantity Transfer]({{ '/papers/exactly-once-quantity-transfer/' | relative_url }}). SRDS Workshops 2015.
- [As Secure as Possible Eventual Consistency: Work in Progress]({{ '/papers/as-secure-as-possible-eventual-consistency/' | relative_url }}). PaPoC 2017.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
