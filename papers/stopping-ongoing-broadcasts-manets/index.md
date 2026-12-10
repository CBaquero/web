---
layout: paper
title: "Stopping Ongoing Broadcasts in Large MANETs"
description: "Simulation study comparing broadcast-stopping search algorithms (BERS, BERS*) with flooding and expanding ring search (ERS, ERS-TTL) for resource discovery in large mobile ad hoc networks: stopping broadcasts sharply cuts retransmissions (energy) on path, tree and random geometric topologies, at some cost in latency."
authors: ["Rui Lima", "Carlos Baquero", "Hugo Miranda"]
venue: "Proceedings of the 1st European Workshop on AppRoaches to MObiquiTous Resilience (ARMOR '12)"
venue_type: conference
firstpage: 1
lastpage: 5
year: 2012
pub_date: "2012/05/08"
publisher: "ACM"
doi: "10.1145/2222436.2222440"
pdf: /pdf/lima2012-stopping-ongoing-broadcasts-armor-authorversion.pdf
pdf_version: "Author's version (camera-ready, April 2012), posted for personal use with the ACM notice."
keywords: ["broadcast", "flooding", "expanding ring search", "BERS", "broadcast cancellation", "resource discovery", "mobile ad hoc networks", "MANET", "wireless underground sensor networks", "energy efficiency", "resilience"]
abstract: |
  Broadcast is a communication primitive building block widely used in mobile ad-hoc networks (MANETs) for the exchange of control packets and resource location for upper level services such as routing and management protocols. Flooding is the most simple broadcast algorithm, but it wastes a lot of energy and bandwidth, as flooding leads to many redundant radio transmissions. An optimization to flooding is to contain it, once the resource has been found. In this paper, we compare the impact on the latency and power consumption of four competing approaches for flooding containment. The results show that stopping ongoing broadcasts can achieve promising performance increases over other flooding base techniques, when applied in large scale MANETs with scarce power resources. In addition, results show that both network topology and the number of copies of the resource influence differently the performance of each searching approach.
bibtex: |
  @inproceedings{LimaBM12,
    author    = {Rui Lima and Carlos Baquero and Hugo Miranda},
    title     = {Stopping ongoing broadcasts in large {MANETs}},
    booktitle = {Proceedings of the 1st European Workshop on AppRoaches to MObiquiTous Resilience, {ARMOR} '12},
    pages     = {1--5},
    publisher = {{ACM}},
    year      = {2012},
    doi       = {10.1145/2222436.2222440}
  }
---

## Summary

In mobile ad hoc networks (MANETs), resources are usually found by **flooding**, which wastes energy and bandwidth on redundant transmissions. **Expanding Ring Search** (ERS, used for example in DSR and AODV) floods repeatedly with growing scope limits (TTLs). Each new attempt starts again from the initiator, and choosing the limits requires knowing the network size. A different strategy is to **stop an ongoing broadcast** once the resource has been found. Blocking ERS (**BERS**) and **BERS\*** slow the query down and then cancel it with a stop message.

This short paper compares the four containment approaches (**ERS, ERS-TTL, BERS and BERS\***) with plain flooding.

- **Setup.** A round-based simulation on **path**, **tree** and **random geometric** topologies. Path and tree topologies model, for example, wireless underground sensor networks, which have very long multi-hop routes.
- **Metrics.** Latency, and a **retransmission ratio** that stands for energy. Both are measured against **resource density**, the fraction of nodes that hold a copy.
- **Results.**
  - Stopping broadcasts **sharply reduces retransmissions** and beats ERS when between about 1% and 15% of nodes hold the resource.
  - The latency cost is much smaller than that of ERS-TTL on random geometric topologies.
  - Topology and the number of resource copies affect each algorithm differently.
  - Stopping broadcasts needs no knowledge of the topology or network size, so it suits dynamic networks.
- **Future directions.** The paper proposes starting the stop message **at the node where the resource is found**. That idea became BCIR in [Broadcast Cancellation in Search Mechanisms]({{ '/papers/broadcast-cancellation-search-mechanisms/' | relative_url }}) (SAC 2013).

## Cite this paper for

- A comparison of **stopping ongoing broadcasts** (BERS, BERS\*) with flooding and **expanding ring search** for resource discovery in large MANETs.
- The **energy versus latency trade-off** of broadcast containment across topologies and resource densities.

## Related papers (Carlos Baquero and co-authors)

- [Broadcast Cancellation in Search Mechanisms]({{ '/papers/broadcast-cancellation-search-mechanisms/' | relative_url }}). SAC 2013.
- [Adaptive Broadcast Cancellation Query Mechanism for Unstructured Networks]({{ '/papers/adaptive-broadcast-cancellation/' | relative_url }}). NGMAST 2015.
