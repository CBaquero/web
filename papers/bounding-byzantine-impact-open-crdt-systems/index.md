---
layout: paper
title: "Bounding Byzantine Impact in Open CRDT Systems"
description: "Byzantine-tolerant CRDTs guarantee validity and convergence, but cannot stop a participant, or a Sybil swarm, from issuing many valid but harmful updates. This paper introduces bounded Byzantine CRDTs: each update carries a proof of work proportional to its semantic impact, under a decentralized, partition-tolerant adaptive difficulty, so an adversary's cumulative impact is bounded by its computational budget."
authors: ["Timothé Albouy", "Carlos Baquero", "Abel Dantas", "Antonio Fernández Anta", "Davide Frey", "Francisco Maia", "César Sánchez"]
venue: "Proceedings of the 13th International Workshop on Principles and Practice of Consistency for Distributed Data (PaPoC 2026)"
venue_type: conference
firstpage: 17
lastpage: 24
year: 2026
pub_date: "2026/04/26"
publisher: "ACM"
doi: "10.1145/3806077.3806698"
pdf: /pdf/albouy2026-bounding-byzantine-impact-papoc-authorversion.pdf
pdf_version: "Authors' final version (May 2026), with a notice naming the Version of Record. Its text is identical to the published paper; the page numbers differ."
other_versions:
  - label: "Companion technical report (Zenodo, CC BY 4.0, with further cost-function examples)"
    url: "https://doi.org/10.5281/zenodo.19368001"
keywords: ["CRDT", "Byzantine fault tolerance", "open systems", "permissionless", "Sybil attacks", "proof of work", "rate limiting", "hash-chained logs", "partially ordered logs", "adaptive difficulty"]
abstract: |
  Conflict-free Replicated Data Types (CRDTs) enable available and eventually consistent data replication without coordination, making them well suited for open and partition-prone environments. Recent work has shown that CRDTs can be extended to tolerate Byzantine faults by ensuring that replicas eventually agree on the validity of operations, even in permissionless settings. However, validity alone does not prevent a Byzantine participant from inflicting unbounded damage by issuing large volumes of adversarial yet well-formed updates. For example, when editing text, an attacker can easily delete prior text. In this paper, we study how to bound the impact of Byzantine behavior in open CRDT systems. We introduce bounded Byzantine CRDTs, a rate-limiting framework for CRDTs in which each update carries an associated cost that limits the influence of adversarial participants relative to the resources they expend. Overall, this work bridges the gap between Byzantine-tolerant CRDTs and resource-bounded adversarial models, providing a principled foundation for deploying CRDTs in fully open, adversarial environments.
bibtex: |
  @inproceedings{AlbouyBDFFMS26,
    author    = {Timoth{\'{e}} Albouy and Carlos Baquero and Abel Dantas and Antonio Fern{\'{a}}ndez Anta and Davide Frey and Francisco Maia and C{\'{e}}sar S{\'{a}}nchez},
    title     = {Bounding Byzantine Impact in Open {CRDT} Systems},
    booktitle = {Proceedings of the 13th International Workshop on Principles and Practice of Consistency for Distributed Data, PaPoC 2026},
    pages     = {17--24},
    publisher = {{ACM}},
    year      = {2026},
    doi       = {10.1145/3806077.3806698}
  }
---

## Summary

CRDTs can be made **Byzantine fault tolerant** even in open, permissionless systems. Updates are placed in a **hash-chained partially ordered log** (a Merkle-DAG), signed by the issuer's public key and linked to their causal predecessors. This detects forgery, history rewriting and malformed logs, and correct nodes converge on which updates are valid.

**Validity is not enough.** A Byzantine node can still issue updates that are well-formed and correctly signed but harmful: deleting a shared document's text, or inc(10 000) on a counter. It can also issue them in unbounded numbers, or split them across many **Sybil** identities, for example as many inc(1) operations. Capping individual operations does not help when identities are free.

This paper proposes **bounded Byzantine CRDTs**, a **resource-bounded adversary model** that complements Byzantine tolerance.

- **Impact-proportional proof of work.** A data-type-specific **cost function** C(op, pk, polog) gives each update a target amount of work.
  - For a counter, inc(n) costs n, so k Sybil inc(1) updates cost the same as one inc(k).
  - For editable sequences, inserts and deletes cost in proportion to their size, and heavily edited regions can be made progressively more expensive to change.
  - A **work function** binds a hash-based proof of work to the update's hash, so it is cheap to verify and costly to produce.
- **Bounded impact property.** An adversary with computational budget B can cause total semantic impact at most proportional to B, however many identities it controls. Correct nodes keep their availability and convergence.
- **Adaptive difficulty without clocks or coordination.**
  - Progress is measured as **work time**, the summed cost in a causally closed view of the log.
  - Updates are assigned to epochs from their causal past, and difficulty is recomputed per epoch from a robust statistic (such as the median) of the time deltas issuers report.
  - Replicas may disagree during partitions but converge once their views merge.
- **Security discussion and alternatives.** The paper examines attempts to bias difficulty, and updates backdated to earlier, cheaper epochs. It discusses verifiable delay functions and proofs of sequential work as future options, and **reputation or endorsement** schemes as alternatives to proof of work, along with their larger attack surface.

## Cite this paper for

- **Bounding the impact**, not just the validity, of Byzantine updates in open CRDT systems.
- **Impact-proportional proof of work** as Sybil-resistant rate limiting for CRDT operations, with cost functions for counters and editable sequences.
- **Partition-tolerant adaptive difficulty** computed deterministically from a partially ordered log.

## Related papers (Carlos Baquero and co-authors)

- [When Latent Agents Lie: KV-Cache Integrity in Multi-Agent LLM Collaboration]({{ '/papers/latent-agents-lie-kv-cache-integrity/' | relative_url }}). arXiv 2026, with Luís Brito, on the security of transported KV-cache state when an agent is malicious, and authenticating it with an HMAC manifest.
- [The CoronaSurveys System for COVID-19 Incidence Data Collection and Processing]({{ '/papers/coronasurveys-system/' | relative_url }}). Frontiers in Computer Science 2021, an earlier paper with Antonio Fernández Anta and Davide Frey, on COVID-19 monitoring with open surveys.
- [As Secure as Possible Eventual Consistency: Work in Progress]({{ '/papers/as-secure-as-possible-eventual-consistency/' | relative_url }}). PaPoC 2017.
- [CRDT-Based Game State Synchronization in Peer-to-Peer VR]({{ '/papers/crdt-game-state-synchronization-p2p-vr/' | relative_url }}). PaPoC 2025.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
