---
layout: paper
title: "Practical Evaluation of the Lasp Programming Model at Large Scale: An Experience Report"
description: "Experience report on running Lasp, a CRDT-based programming model, on up to 1024 nodes in Amazon EC2: datacenter vs. hybrid-gossip topologies, state-based vs. delta-based dissemination, and the engineering tools (Partisan, Sprinter, a workflow CRDT) needed to run the experiments."
authors: ["Christopher S. Meiklejohn", "Vitor Enes", "Junghun Yoo", "Carlos Baquero", "Peter Van Roy", "Annette Bieniusa"]
venue: "Proceedings of the 19th International Symposium on Principles and Practice of Declarative Programming (PPDP '17)"
venue_type: conference
firstpage: 109
lastpage: 114
year: 2017
pub_date: "2017/10"
publisher: "ACM"
doi: "10.1145/3131851.3131862"
pdf: /pdf/meiklejohn2017-lasp-large-scale-ppdp-authorversion.pdf
pdf_version: "Author's version (camera-ready, as posted on arXiv in August 2017), with the ACM notice."
other_versions:
  - label: "arXiv:1708.06423"
    url: "https://arxiv.org/abs/1708.06423"
keywords: ["Lasp", "CRDT", "programming models", "weak consistency", "large-scale evaluation", "hybrid gossip", "HyParView", "delta-state CRDTs", "Partisan", "Erlang", "Amazon EC2", "experience report"]
abstract: |
  Programming models for building large-scale distributed applications assist the developer in reasoning about consistency and distribution. However, many of the programming models for weak consistency, which promise the largest scalability gains, have little in the way of evaluation to demonstrate the promised scalability. We present an experience report on the implementation and large-scale evaluation of one of these models, Lasp, originally presented at PPDP '15, which provides a declarative, functional programming style for distributed applications. We demonstrate the scalability of Lasp's prototype runtime implementation up to 1024 nodes in the Amazon cloud computing environment. It achieves high scalability by uniquely combining hybrid gossip with a programming model based on convergent computation. We report on the engineering challenges of this implementation and its evaluation, specifically related to operating research prototypes in a production cloud environment.
bibtex: |
  @inproceedings{MeiklejohnEYBVB17,
    author    = {Christopher S. Meiklejohn and Vitor Enes and Junghun Yoo and Carlos Baquero and Peter Van Roy and Annette Bieniusa},
    title     = {Practical evaluation of the Lasp programming model at large scale: an experience report},
    booktitle = {Proceedings of the 19th International Symposium on Principles and Practice of Declarative Programming, {PPDP} 2017},
    pages     = {109--114},
    publisher = {{ACM}},
    year      = {2017},
    doi       = {10.1145/3131851.3131862}
  }
---

## Summary

Many programming models for weakly consistent distributed applications promise scalability, but few are evaluated at scale. **Lasp**, presented at PPDP 2015, is a declarative, functional programming model whose values are CRDTs combined by asynchronous dataflow. This experience report describes building a scalable runtime for Lasp and evaluating it on **up to 1024 nodes in Amazon EC2**. The cluster was 70 EC2 instances subdivided with Apache Mesos, at a cost of about €9000.

- **Application.** An **advertisement counter**. Grow-only counters track impressions, an add-wins set holds the advertisements, and a dataflow computation derives which advertisements may still be shown. Clients keep counting offline and synchronize later.
- **Runtime.** An eventually consistent store with two topologies and two dissemination strategies:
  - topologies: **Datacenter Lasp** (a client-server star) and **Hybrid Gossip Lasp** (a peer-to-peer overlay inspired by HyParView and Plumtree);
  - dissemination: **state-based** (send full objects) and **delta-based** (send [δ-mutations]({{ '/papers/delta-state-crdts/' | relative_url }})).
- **Engineering for scale.**
  - **Partisan** replaces Distributed Erlang, which has known scalability problems beyond about 50 nodes, with a pluggable communication layer that supports several topologies.
  - **Sprinter** handles cluster discovery and checks that the overlay is connected.
  - A **Workflow CRDT** (a sequence of grow-only maps of per-node flags) coordinates experiment phases without a central task, which had become a bottleneck.
- **Results.**
  - Datacenter Lasp transmits the least state, because it has no redundancy, but it only scaled to 256 clients per server and has a single point of failure.
  - With Hybrid Gossip, **delta-based dissemination clearly reduces transmission** while keeping the overlay's fault tolerance.
  - Hybrid Gossip reached 1024 nodes before Apache Mesos itself became the limiting factor.

## Cite this paper for

- A **large-scale evaluation (1024 nodes) of a CRDT-based programming model**, Lasp, in a public cloud.
- Evidence that **delta-based dissemination** reduces state transmission in **hybrid-gossip overlays** without giving up fault tolerance.
- Practical lessons on **operating research prototypes at scale**: replacing Distributed Erlang (Partisan), checking cluster connectivity, and coordination-free experiment control with a **workflow CRDT**.

## Implementations

- [lasp-lang/lasp](https://github.com/lasp-lang/lasp): the Lasp prototype in Erlang (now archived).
- [lasp-lang/partisan](https://github.com/lasp-lang/partisan): the Partisan communication layer described here. It continues as a separate, actively developed distributed-programming library for the Erlang VM, with its own paper (USENIX ATC 2019, by Meiklejohn, Miller and Alvaro).

## Related papers (Carlos Baquero and co-authors)

- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018, the delta-based dissemination evaluated here.
- [Efficient Synchronization of State-based CRDTs]({{ '/papers/efficient-synchronization-state-based-crdts/' | relative_url }}). ICDE 2019.
- [Join Decompositions for Efficient Synchronization of CRDTs after a Network Partition]({{ '/papers/join-decompositions-crdt-synchronization/' | relative_url }}). PMLDC 2016, implemented in the Lasp CRDT library.
