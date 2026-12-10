---
layout: paper
title: "As Secure as Possible Eventual Consistency: Work in Progress"
description: "Work-in-progress protocol (Byzec) that makes eventually consistent replication tolerate Byzantine servers and clients without hurting availability: servers serve clients under eventual consistency, while a background BFT cluster certifies consistent data offsets formed by causally stable operations."
authors: ["Ali Shoker", "Houssam Yactine", "Carlos Baquero"]
venue: "Proceedings of the 3rd International Workshop on Principles and Practice of Consistency for Distributed Data (PaPoC '17)"
venue_type: conference
firstpage: 1
lastpage: 5
year: 2017
pub_date: "2017/04"
publisher: "ACM"
doi: "10.1145/3064889.3064895"
pdf: /pdf/shoker2017-as-secure-as-possible-ec-papoc-draft.pdf
pdf_version: "Authors' draft (copy from the INESC TEC repository), with the ACM author-version notice added. It still shows the ACM template placeholders (\"Conference'17\", DOI \"nnnnnnn\") and the subtitle \"A Draft of the Work in Progress\"; the correct DOI is in the notice at the top."
other_versions:
  - label: "INESC TEC repository record (open access)"
    url: "https://repositorio.inesctec.pt/handle/123456789/5729"
keywords: ["eventual consistency", "Byzantine fault tolerance", "security", "availability", "CRDT", "causal stability", "certificates", "BFT state machine replication", "reliable causal broadcast"]
abstract: |
  Eventual consistency (EC) is a relaxed data consistency model that, driven by the CAP theorem, trades prompt consistency for high availability. Although, this model has shown to be promising and greatly adopted by industry, the state of the art only assumes that replicas can crash and recover. However, a Byzantine replica (i.e., arbitrary or malicious) can hamper the eventual convergence of replicas to a global consistent state, thus compromising the entire service. Classical BFT state machine replication protocols cannot solve this problem due to the blocking nature of consensus, something at odd with the availability via replica divergence in the EC model. In this work in progress paper, we introduce a new secure highly available protocol for the EC model that assumes a fraction of replicas and any client can be Byzantine. To respect the essence of EC, the protocol gives priority to high availability, and thus Byzantine detection is performed off the critical path on a consistent data offset. The paper concisely explains the protocol and discusses its feasibility. We aim at presenting a more comprehensive and empirical study in the future.
bibtex: |
  @inproceedings{ShokerYB17,
    author    = {Ali Shoker and Houssam Yactine and Carlos Baquero},
    title     = {As Secure as Possible Eventual Consistency: Work in Progress},
    booktitle = {Proceedings of the 3rd International Workshop on Principles and Practice of Consistency for Distributed Data, PaPoC@EuroSys 2017},
    pages     = {1--5},
    publisher = {{ACM}},
    year      = {2017},
    doi       = {10.1145/3064889.3064895}
  }
---

## Summary

Eventually consistent systems assume replicas may crash and recover, but not that they behave arbitrarily or maliciously. A single **Byzantine** server that applies operations incorrectly can prevent convergence. Classical BFT state-machine replication does not fit eventual consistency, because it orders every operation by consensus, which blocks clients. Earlier attempts to combine the two still block clients, or require replacing deployed middleware. This work-in-progress paper proposes **Byzec**, a layered protocol that makes eventual consistency "as secure as possible" **without reducing availability**.

- **Model.** Geo-replicated application servers serve clients under eventual consistency, with CRDTs and reliable causal broadcast. Up to *f* of 3*f*+1 servers, and any client, may be Byzantine. A separate black-box **BFT cluster** (e.g., PBFT or Zyzzyva) runs in the background.
- **Certified consistent offsets.** Once operations become **causally stable**, the data state they define must be the same at all correct servers. Off the critical path, servers send digests of this **consistent data offset** to the BFT cluster, which produces a signed **certificate**.
- **Client side.** Clients get the latest certificate with each reply.
  - With a valid certificate, the certified part of the data is known to be fault-free; operations beyond it are not yet guaranteed.
  - With an invalid or stale certificate, the client switches servers, presenting the proof of misbehaviour, and rolls back its non-certified operations.
- **A spectrum of choices.** Non-sensitive clients can ignore certificates, as in current systems. Conservative clients can read only certified (possibly stale) data. Others can accept a bounded number of uncertified operations that may later be rolled back.

The argument is that adopters of eventual consistency already trade strong consistency for availability, and would similarly accept detecting Byzantine faults after the fact rather than preventing them on the critical path. A fuller design was later published by Yactine, Shoker and Younes as [ASPAS: As Secure as Possible Available Systems](https://doi.org/10.1007/978-3-030-78198-9_4) (DAIS 2021, [open copy on HAL](https://inria.hal.science/hal-03384864v1)).

## Cite this paper for

- **Byzantine fault tolerance for eventually consistent (CRDT-based) systems** that does not block clients.
- Detecting Byzantine behaviour **off the critical path** by certifying consistent data offsets built from **causally stable** operations with a background BFT cluster.
- Trading security guarantees for availability in the same way eventual consistency trades consistency for availability.

## Related papers (Carlos Baquero and co-authors)

- [Bounding Byzantine Impact in Open CRDT Systems]({{ '/papers/bounding-byzantine-impact-open-crdt-systems/' | relative_url }}). PaPoC 2026, which adds impact-proportional proof of work to Byzantine-tolerant CRDTs.
- [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). DAIS 2014, the source of the causal-stability notion used here.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [Exactly-Once Quantity Transfer]({{ '/papers/exactly-once-quantity-transfer/' | relative_url }}). SRDS Workshops 2015.
