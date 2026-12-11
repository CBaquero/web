---
layout: paper
title: "Aggregation Protocols in Light of Reliable Communication"
description: "Empirical study of gossip-based aggregation protocols under message loss, duplication and network partitions: Push-Sum (PS), Flow Updating (FU) and Distributed Random Grouping (DRG). It asks whether handling faults in a simple reliable (exactly-once) communication layer beats making the protocols themselves fault-tolerant. FU is natively robust to loss and duplication but perturbed by partitions. PS and DRG need the reliable layer to conserve mass. With it, PS is the most accurate and fastest above degree 10, while for DRG the cost is not worth it. No protocol fits all cases."
authors: ["Ziad Kassam", "Ali Shoker", "Paulo Sérgio Almeida", "Carlos Baquero"]
venue: "2017 IEEE 16th International Symposium on Network Computing and Applications (NCA)"
venue_type: conference
firstpage: 1
lastpage: 4
year: 2017
pub_date: "2017/10"
publisher: "IEEE"
doi: "10.1109/NCA.2017.8171346"
pdf: /pdf/kassam2017-aggregation-reliable-communication-nca-authorversion.pdf
pdf_version: "Authors' version (final text, January 2018; the copy deposited in the INESC TEC and University of Minho repositories), with the IEEE notice. Its title still carries the label \"(Internal Draft)\"."
keywords: ["aggregation protocols", "gossip", "Push-Sum", "Flow Updating", "distributed random grouping", "message loss", "message duplication", "network partitions", "exactly-once delivery", "reliable communication", "wireless ad-hoc networks"]
abstract: |
  Aggregation protocols allow for distributed lightweight computations deployed on ad-hoc networks in a peer-to-peer fashion. Due to reliance on wireless technology, the communication medium is often hostile which makes such protocols susceptible to correctness and performance issues. In this paper, we study the behavior of aggregation protocols when subject to communication failures: message loss, duplication, and network partitions. We show that resolving communication failures at the communication layer, through a simple reliable communication layer, reduces the overhead of using alternative fault tolerance techniques at upper layers, and also preserves the original accuracy and simplicity of protocols. The empirical study we drive shows that tradeoffs exist across various aggregation protocols, and there is no one-size-fits-all protocol.
bibtex: |
  @inproceedings{KassamSAB17,
    author    = {Ziad Kassam and Ali Shoker and Paulo S{\'{e}}rgio Almeida and Carlos Baquero},
    title     = {Aggregation protocols in light of reliable communication},
    booktitle = {16th {IEEE} International Symposium on Network Computing and Applications, {NCA} 2017},
    pages     = {1--4},
    publisher = {{IEEE} Computer Society},
    year      = {2017},
    doi       = {10.1109/NCA.2017.8171346}
  }
---

## Summary

Gossip-based **aggregation protocols**, which compute averages, sums and counts in a peer-to-peer way, often run over hostile wireless networks. Classical protocols such as **Push-Sum (PS)** and **Distributed Random Grouping (DRG)** rely on **mass conservation**, so a lost or duplicated message corrupts the result. Fault-tolerant variants add complexity and can hurt accuracy and performance. This paper asks whether it is better to fix faults where they arise: put a **simple reliable, exactly-once communication layer** under the classical protocols.

- **Protocols compared.**
  - **PS** and **DRG**, plain and with the reliable layer (FTPS and FTDRG).
  - **Flow Updating (FU)**, which is idempotent and natively tolerates loss and duplication.
  - Push-Flow was also tried, but lost significant accuracy with 1,000 nodes.
- **Setup.** A simulator with random graphs of 1,000 nodes and degree 3 to 20, under loss, duplication and partitions. Accuracy is measured as normalized RMSE, and speed as iterations to converge.
- **Findings.**
  - **Fault-free.** PS and DRG converge much faster as the degree grows, PS faster than DRG at low degree. FU is fastest around degree 7 and needs more iterations beyond that.
  - **Loss and duplication.** FU needs no reliable layer. PS and DRG keep their accuracy only with it, at an estimated retransmission cost of about 25% at 20% loss.
  - **Partitions.** FU's estimates are temporarily perturbed. Since partitions are likelier at low degree, FU is best avoided there unless the application tolerates the perturbation.
  - **Overhead.** The reliable layer's extra header size is small.
  - **Overall.** With the reliable layer, **PS is the most accurate and fastest above degree 10**. For DRG the cost is not worth it. **There is no one-size-fits-all aggregation protocol.**
- **Limitations.** Congestion and interference are not modelled.

## Cite this paper for

- **Handling communication faults below aggregation protocols**: a simple exactly-once layer keeps Push-Sum's mass conservation, accuracy and simplicity, instead of a fault-tolerant redesign.
- **An empirical comparison of Push-Sum, Flow Updating and Distributed Random Grouping** under loss, duplication and partitions.
- **Trade-offs**: FU is robust to loss and duplication but perturbed by partitions; PS with a reliable layer wins at higher degrees.

## Related papers (Carlos Baquero and co-authors)

- [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}). Journal of Parallel and Distributed Computing, the Flow Updating protocol compared here.
- [Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/fault-tolerant-aggregation-dynamic-networks/' | relative_url }}). SRDS 2010, the conference version of Flow Updating.
- [Exactly-Once Quantity Transfer]({{ '/papers/exactly-once-quantity-transfer/' | relative_url }}). SRDS Workshops 2015, the exactly-once protocol that inspired the reliable layer used here.
- [Fast Estimation of Aggregates in Unstructured Networks]({{ '/papers/fast-estimation-aggregates-unstructured-networks/' | relative_url }}). ICAS 2009, another aggregation technique (Extrema Propagation).
