---
layout: paper
title: "Fast Distributed Computation of Distances in Networks"
description: "A synchronous distributed algorithm that computes node eccentricity, network diameter and radius at every node without building BFS trees, by propagating candidate values early with local convergence detection; it computes the diameter within 3D+1 rounds and the radius within 2D+2R rounds, versus 4D+2 for the classic approach, with the same message complexity."
authors: ["Paulo Sérgio Almeida", "Carlos Baquero", "Alcino Cunha"]
venue: "2012 IEEE 51st Conference on Decision and Control (CDC)"
venue_type: conference
firstpage: 5215
lastpage: 5220
year: 2012
pub_date: "2012/12"
publisher: "IEEE"
doi: "10.1109/CDC.2012.6426872"
pdf: /pdf/almeida2012-distributed-distances-cdc-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, September 2012), with the IEEE notice."
other_versions:
  - label: "Earlier preprint: arXiv 1111.6087"
    url: "https://arxiv.org/abs/1111.6087"
keywords: ["distributed algorithms", "network diameter", "radius", "eccentricity", "center nodes", "synchronous networks", "breadth-first search", "convergence detection", "termination", "round complexity"]
abstract: |
  This paper presents a distributed algorithm to simultaneously compute the diameter, radius and node eccentricity in all nodes of a synchronous network. Such topological information may be useful as input to configure other algorithms. Previous approaches have been modular, progressing in sequential phases using building blocks such as BFS tree construction, thus incurring longer executions than strictly required. We present an algorithm that, by timely propagation of available estimations, achieves a faster convergence to the correct values. We show local criteria for detecting convergence in each node. The algorithm avoids the creation of BFS trees and simply manipulates sets of node ids and hop counts. For the worst scenario of variable start times, each node i with eccentricity ecc(i) can compute: the node eccentricity in diam(G)+ecc(i)+2 rounds; the diameter in 2 diam(G)+ecc(i)+2 rounds; and the radius in diam(G)+ecc(i)+2 radius(G) rounds.
bibtex: |
  @inproceedings{AlmeidaBC12,
    author    = {Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Alcino Cunha},
    title     = {Fast distributed computation of distances in networks},
    booktitle = {Proceedings of the 51st {IEEE} Conference on Decision and Control, {CDC} 2012},
    pages     = {5215--5220},
    publisher = {{IEEE}},
    year      = {2012},
    doi       = {10.1109/CDC.2012.6426872}
  }
---

## Summary

Knowing the **diameter**, **radius** and each node's **eccentricity** helps configure other distributed algorithms. Examples include terminating leader election, calibrating time-to-live values, and picking **center nodes** as coordinators. The classic approach builds a **BFS tree** rooted at every node, computes eccentricities, and then reuses the trees to aggregate the maximum and minimum. That takes up to **4D + 2 rounds**.

This paper gives a faster, non-modular algorithm for **synchronous networks**.

- **Early propagation.** Instead of separate phases, nodes propagate **candidate** eccentricities, maximums and minimums as soon as they have them, before the values have stabilized. Nodes manipulate only sets of node ids and hop counts, with no BFS trees.
- **Local convergence detection.** Local criteria let each node detect when its own values are final, which is the main difficulty of this approach.
- **Bounds.** These hold with variable start times, so one or more nodes can start with no coordination. Each node i computes:
  - its eccentricity by round D + ecc(i) + 2;
  - the **diameter** by round 2D + ecc(i) + 2, at most **3D + 1**;
  - the **radius** by round D + ecc(i) + 2R, at most **2D + 2R**.
- **Same costs as the classic approach.** Message complexity is Θ(\|V\| \|E\| log \|V\|) bits, with the same space and computation. The algorithm also slightly improves the bounds for finding center nodes, without needing a special initiator.

## Cite this paper for

- A **fast distributed algorithm for diameter, radius and eccentricity** at all nodes of a synchronous network.
- Improving the round bounds of the classic BFS-based approach (from 4D + 2 to 3D + 1 for the diameter) by **early propagation of candidate values** with local convergence detection.

## Related papers (Carlos Baquero and co-authors)

- [Probabilistic Estimation of Network Size and Diameter]({{ '/papers/probabilistic-estimation-network-size-diameter/' | relative_url }}). LADC 2009, probabilistic diameter estimation with Extrema Propagation.
- [Extrema Propagation: Fast Distributed Estimation of Sums and Network Sizes]({{ '/papers/extrema-propagation/' | relative_url }}). IEEE TPDS 2012.
