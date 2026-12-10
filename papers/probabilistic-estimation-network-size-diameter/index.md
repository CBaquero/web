---
layout: paper
title: "Probabilistic Estimation of Network Size and Diameter"
description: "Extrema Propagation for network size estimation, studied with asynchronous rounds inside the NeEM epidemic multicast framework (emulated with ModelNet), extended to estimate the network diameter from the hop counts of the propagated minimums, with a per-neighbour message optimization that cuts communication by up to 18–29%."
authors: ["Jorge C. S. Cardoso", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "2009 Fourth Latin-American Symposium on Dependable Computing (LADC)"
venue_type: conference
firstpage: 33
lastpage: 40
year: 2009
pub_date: "2009/09"
publisher: "IEEE"
doi: "10.1109/LADC.2009.19"
pdf: /pdf/cardoso2009-network-size-diameter-ladc-accepted.pdf
pdf_version: "Author's accepted manuscript (final version, June 2009), with the IEEE notice."
keywords: ["network size estimation", "network diameter estimation", "Extrema Propagation", "distributed aggregation", "probabilistic estimation", "asynchronous rounds", "epidemic multicast", "NeEM", "ModelNet", "eccentricity"]
abstract: |
  Determining the size of a network and its diameter are important functions in distributed systems, as there are a number of algorithms which rely on such parameters, or at least on estimates of those values. The Extrema Propagation technique allows the estimation of the size of a network in a fast, distributed and fault tolerant manner. The technique was previously studied in a simulation setting where rounds advance synchronously and where there is no message loss. This work presents two main contributions. The first, is the study of the Extrema Propagation technique under asynchronous rounds and integrated in the Network Friendly Epidemic Multicast (NeEM) framework. The second, is the evaluation of a diameter estimation technique associated with the Extrema Propagation. This study also presents a small enhancement to the Extrema Propagation in terms of communication cost and points out some other possible enhancements. Results show that there is a clear trade-off between time and communication that must be considered when configuring the protocol—a faster convergence time implies a higher communication cost. Results also show that its possible to reduce the total communication cost by more than 18% using a simple approach. The diameter estimation technique is shown to have a relative error of less than 10% even when using a small sample of nodes.
bibtex: |
  @inproceedings{CardosoBA09,
    author    = {Jorge C. S. Cardoso and Carlos Baquero and Paulo S{\'{e}}rgio Almeida},
    title     = {Probabilistic Estimation of Network Size and Diameter},
    booktitle = {Fourth Latin-American Symposium on Dependable Computing, {LADC} 2009},
    pages     = {33--40},
    publisher = {{IEEE} Computer Society},
    year      = {2009},
    doi       = {10.1109/LADC.2009.19}
  }
---

## Summary

Many distributed algorithms need an estimate of the **network size**, for example to size DHT routing tables or to set gossip fanout. Others need its **diameter**, for example to set time-to-live fields. [Extrema Propagation]({{ '/papers/extrema-propagation/' | relative_url }}) estimates network size quickly, in a fully distributed way and tolerating message loss. Each node generates K random values, the nodes propagate the **minimums** of these values, and the size is estimated from them. Until this paper it had only been studied in synchronous, lossless simulations.

This paper makes three contributions.

- **Asynchronous rounds in a real framework.** Extrema Propagation was integrated into the **NeEM** (Network-friendly Epidemic Multicast) framework and evaluated with 800 clients on the **ModelNet** network emulator.
  - Waiting for every neighbour in each round can deadlock, so nodes advance after a fraction of their neighbours have replied, after a timeout, or both.
  - Results show a clear **time versus communication trade-off**: faster rounds converge faster but send more messages.
- **Diameter estimation.** Each node also keeps a **hop count** for every minimum it holds.
  - After convergence, the largest hop count at a node estimates its **eccentricity**. The maximum over all nodes estimates the **diameter**, and is exact when one of the minimums came from a peripheral node.
  - With only K = 10, the relative error is about **10%**.
- **Message size optimization.** A node sends each neighbour only the entries that improve what that neighbour last sent, as (index, value) pairs, falling back to the full vector when that is shorter.
  - Communication drops by about 3% to 8% without extra rounds, and by up to **18%**, or 29% with diameter estimation, when safeguard rounds are added.

## Cite this paper for

- **Distributed estimation of network diameter** with Extrema Propagation, from hop counts to the propagated minimums.
- **Extrema Propagation under asynchronous rounds**, in an epidemic multicast framework (NeEM), and its time versus communication trade-off.
- **Per-neighbour delta messages** that reduce Extrema Propagation's communication cost.

## Related papers (Carlos Baquero and co-authors)

- [Fast Distributed Computation of Distances in Networks]({{ '/papers/fast-distributed-computation-distances/' | relative_url }}). IEEE CDC 2012, exact distributed computation of diameter, radius and eccentricity.
- [Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes]({{ '/papers/extrema-propagation/' | relative_url }}). IEEE TPDS 2012.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE COMST 2015.
- [Fault-Tolerant Aggregation by Flow Updating]({{ '/papers/fault-tolerant-aggregation-flow-updating/' | relative_url }}). DAIS 2009.
