---
layout: paper
title: "Adaptive Broadcast Cancellation Query Mechanism for Unstructured Networks"
description: "ABC, a resource-discovery protocol for unstructured wireless (sensor) networks that learns from previous queries: nodes keep Linear Bloom Filters of confidence values about where resources are, and relay queries faster towards the expected resource while keeping delays elsewhere so that broadcast cancellation can limit transmissions."
authors: ["Rui Lima", "Carlos Baquero", "Hugo Miranda"]
venue: "2015 9th International Conference on Next Generation Mobile Applications, Services and Technologies (NGMAST)"
venue_type: conference
firstpage: 176
lastpage: 181
year: 2015
pub_date: "2015/09"
publisher: "IEEE"
doi: "10.1109/NGMAST.2015.41"
pdf: /pdf/lima2015-adaptive-broadcast-cancellation-ngmast-accepted.pdf
pdf_version: "Author's accepted manuscript (July 2015; the same file as in the INESC TEC repository), with the IEEE notice."
other_versions:
  - label: "INESC TEC repository record (open access)"
    url: "https://repositorio.inesctec.pt/handle/123456789/7486"
keywords: ["resource discovery", "wireless sensor networks", "unstructured networks", "flooding", "broadcast cancellation", "expanding ring search", "Bloom filters", "Linear Bloom Filter", "energy efficiency", "latency", "ns-2"]
abstract: |
  The availability of cheap wireless sensors boosted the emergence of unstructured networks using wireless technologies with decentralised administration. However, a simple task such as learning the temperature needs a discovery service to find a thermometer among all the sensors. In general, resource discovery relies on flooding mechanisms that waste energy and compromises system availability. Energy efficient strategies limit the exploration area, but with a significant impact on latency. The paper proposes ABC (Adaptive Broadcast Cancellation), a new algorithm that uses the knowledge acquired in previous discoveries to accelerate queries towards the resource. Knowledge is stored in a variation of Bloom filters, thus contributing for an efficient utilization of the sensors limited memory.
bibtex: |
  @inproceedings{LimaBM15,
    author    = {Rui Lima and Carlos Baquero and Hugo Miranda},
    title     = {Adaptive Broadcast Cancellation Query Mechanism for Unstructured Networks},
    booktitle = {9th International Conference on Next Generation Mobile Applications, Services and Technologies, {NGMAST} 2015},
    pages     = {176--181},
    publisher = {{IEEE}},
    year      = {2015},
    doi       = {10.1109/NGMAST.2015.41}
  }
---

## Summary

Finding a resource in an unstructured wireless network, such as a thermometer among many sensors, usually relies on **flooding**, which wastes energy. Protocols such as Expanding Ring Search and **broadcast cancellation** (BERS\*, BCIR\*) limit the scope of a query by delaying its propagation more with each hop, which leaves time for a cancellation message to stop it once the resource is found. That saves transmissions but adds latency, and these protocols learn nothing from earlier queries.

**ABC (Adaptive Broadcast Cancellation)** uses the knowledge gained from previous queries.

- **Linear Bloom Filters (LBF).** A Bloom filter variant whose positions hold confidence values in [0, 1] instead of bits. A node sets confidence 1 for the resources it hosts. LBFs from neighbours are merged with attenuation per hop, so confidence forms a **gradient towards each resource**. LBFs are piggybacked on query messages, so the knowledge spreads without extra messages.
- **Adaptive delay.** Nodes relay a query **faster in the direction where the resource is expected**. Elsewhere they keep the delay, so that cancellation still limits the number of retransmissions.
- **Evaluation (ns-2).** ABC is compared with flooding and BCIR\* on random geometric, Manhattan, equidistant grid and mine-like topologies. ABC significantly reduces end-to-end latency, with gains that grow with the distance to the resource. For resources six or more hops away it also needs fewer transmissions than BCIR\*.

## Cite this paper for

- **Adaptive broadcast cancellation** for resource discovery in unstructured wireless and sensor networks, which learns from previous queries.
- **Linear Bloom Filters**: Bloom filters holding confidence values that form a gradient towards resources.
- Reducing the **latency/energy trade-off** of query flooding and expanding ring search.

## Implementations

- [rmlima/BCUN](https://github.com/rmlima/BCUN): the first author's simulation code (2018 snapshot). It extends ns-2 with flooding, BERS, BCIR and ABC. In the ns-2 code, ABC's agent with its Linear Bloom Filter is under `ns2/gbc`.

## Related papers (Carlos Baquero and co-authors)

- [Broadcast Cancellation in Search Mechanisms]({{ '/papers/broadcast-cancellation-search-mechanisms/' | relative_url }}). SAC 2013, which introduced BCIR and BCIR\*.
- [Stopping Ongoing Broadcasts in Large MANETs]({{ '/papers/stopping-ongoing-broadcasts-manets/' | relative_url }}). ARMOR 2012.
- [Scalable Bloom Filters]({{ '/papers/scalable-bloom-filters/' | relative_url }}). Information Processing Letters, 2007.
