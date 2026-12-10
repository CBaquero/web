---
layout: paper
title: "Broadcast Cancellation in Search Mechanisms"
description: "BCIR (Broadcast Cancellation Initiated on Resource): stopping a resource-discovery broadcast in unstructured/MANET networks by starting the cancellation at the node that found the resource, compared analytically and by simulation with BERS and BERS*; BCIR* keeps BERS* latency with fewer retransmissions."
authors: ["Rui Lima", "Carlos Baquero", "Hugo Miranda"]
venue: "Proceedings of the 28th Annual ACM Symposium on Applied Computing (SAC '13)"
venue_type: conference
firstpage: 548
lastpage: 553
year: 2013
pub_date: "2013/03/18"
publisher: "ACM"
doi: "10.1145/2480362.2480467"
pdf: /pdf/lima2013-broadcast-cancellation-sac-authorversion.pdf
pdf_version: "Author's version (camera-ready, December 2012), posted for personal use with the ACM notice."
keywords: ["broadcast cancellation", "resource discovery", "search", "unstructured networks", "mobile ad hoc networks", "MANET", "expanding ring search", "BERS", "BCIR", "energy efficiency", "latency"]
abstract: |
  Searching for resources over unstructured networks is usually supported by broadcast communication primitives. Ideally, the broadcast process should be cancelled as soon as possible after a successful discovery, to avoid flooding the entire network. However, cancelling an ongoing broadcast is challenging and may increase the number of exchanged messages. In this paper, we compare the cancellation mechanisms used by BERS and BERS* with new proposed cancellation approaches BCIR and BCIR*. The formulation of a simplified analytical model and the simulation results show that: i) it is possible to reduce the number of retransmitted messages, without increasing the latency observed in BERS*; and ii) BCIR is more energy efficient, which can contribute to extend the availability of mobile battery powered devices.
bibtex: |
  @inproceedings{LimaBM13,
    author    = {Rui Lima and Carlos Baquero and Hugo Miranda},
    title     = {Broadcast cancellation in search mechanisms},
    booktitle = {Proceedings of the 28th Annual {ACM} Symposium on Applied Computing, {SAC} '13},
    pages     = {548--553},
    publisher = {{ACM}},
    year      = {2013},
    doi       = {10.1145/2480362.2480467}
  }
---

## Summary

In unstructured and mobile ad hoc networks (MANETs), resources are usually found by **broadcasting** a query. Ideally the broadcast stops as soon as the resource is found, rather than flooding the whole network. Blocking Expanding Ring Search (**BERS**) delays each relay of the query by twice the node's hop count. The node holding the resource answers the initiator, which then broadcasts a cancellation (stop) message that catches the query at the same hop. **BERS\*** halves the delay to lower latency, at the cost of one extra hop of retransmissions.

This paper proposes **BCIR (Broadcast Cancellation Initiated on Resource)**.

- **Cancellation starts at the resource.** The node that holds the resource starts the cancellation immediately, at the periphery of the search ring. The stop message does not wait for the answer to reach the initiator. As with BERS and BERS\*, there are two variants: **BCIR**, with the 2 × hop-count delay, and **BCIR\***, with the halved hop-count delay.
- **Analytical model.** A simplified model gives expressions for **latency** and **retransmission ratio** for BERS, BERS\*, BCIR and BCIR\*.
- **Simulation.** A round-based simulator on random geometric networks confirms the model.
  - **BCIR\*** matches the latency of BERS\* with **fewer retransmissions**, so it uses less energy on battery-powered devices.
  - Its advantage is largest when resources are scarce.

The later [ABC protocol]({{ '/papers/adaptive-broadcast-cancellation/' | relative_url }}) (NGMAST 2015) builds on BCIR\* and learns from earlier queries to reduce latency further.

## Cite this paper for

- **BCIR / BCIR\***: broadcast cancellation initiated at the node holding the resource, for resource discovery in unstructured networks and MANETs.
- An **analytical model** of latency and retransmissions for expanding ring search with cancellation (BERS, BERS\*).

## Implementations

- [rmlima/BCUN](https://github.com/rmlima/BCUN): the first author's simulation code (2018 snapshot). `BERSComparingSAC/` contains the round-based Python simulation comparing BERS, BERS\*, BCIR and BCIR\*. `ns2/bcir` contains a later ns-2 implementation of BCIR.

## Related papers (Carlos Baquero and co-authors)

- [Stopping Ongoing Broadcasts in Large MANETs]({{ '/papers/stopping-ongoing-broadcasts-manets/' | relative_url }}). ARMOR 2012, the earlier comparison of BERS, BERS\* and expanding ring search.
- [Adaptive Broadcast Cancellation Query Mechanism for Unstructured Networks]({{ '/papers/adaptive-broadcast-cancellation/' | relative_url }}). NGMAST 2015.
