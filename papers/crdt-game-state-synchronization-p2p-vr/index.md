---
layout: paper
title: "CRDT-Based Game State Synchronization in Peer-to-Peer VR"
description: "BrickSync, a Unity prototype for Meta Quest 3 in which users collaboratively manipulate virtual objects with no game server: object state is synchronized by CRDTs over peer-to-peer WebRTC channels. It moves from operation-based to state-based CRDTs (the MV-Transformer) and measures P2P latency about 75% lower than via a remote server."
authors: ["Abel Dantas", "Carlos Baquero"]
venue: "Proceedings of the 12th Workshop on Principles and Practice of Consistency for Distributed Data (PaPoC 2025)"
venue_type: conference
firstpage: 45
lastpage: 55
year: 2025
pub_date: "2025/03/30"
publisher: "ACM"
doi: "10.1145/3721473.3722144"
pdf: /pdf/dantas2025-crdt-game-state-vr-papoc-published.pdf
pdf_version: "Published version, open access under a Creative Commons Attribution-ShareAlike 4.0 International licence (CC BY-SA 4.0). These are pages 45–55 of the PaPoC 2025 proceedings, unchanged."
keywords: ["CRDT", "virtual reality", "peer-to-peer", "game state synchronization", "WebRTC", "low latency", "collaborative systems", "state-based CRDTs", "Unity", "Meta Quest 3"]
abstract: |
  Virtual presence demands ultra-low latency, a factor that centralized architectures, by their nature, cannot minimize. Local peer-to-peer architectures offer a compelling alternative, but also pose unique challenges in terms of network infrastructure.

  This paper introduces a prototype leveraging Conflict-Free Replicated Data Types (CRDTs) to enable real-time collaboration in a shared virtual environment. Using this prototype, we investigate latency, synchronization, and the challenges of decentralized coordination in dynamic non-Byzantine contexts.

  We aim to question prevailing assumptions about decentralized architectures and explore the practical potential of P2P in advancing virtual presence. This work challenges the constraints of mediated networks and highlights the potential of decentralized architectures to redefine collaboration and interaction in digital spaces.
bibtex: |
  @inproceedings{DantasB25,
    author    = {Abel Dantas and Carlos Baquero},
    title     = {{CRDT}-Based Game State Synchronization in Peer-to-Peer {VR}},
    booktitle = {Proceedings of the 12th Workshop on Principles and Practice of Consistency for Distributed Data, PaPoC 2025},
    pages     = {45--55},
    publisher = {{ACM}},
    year      = {2025},
    doi       = {10.1145/3721473.3722144}
  }
---

## Summary

Collaborative VR is very sensitive to latency, and cloud-mediated architectures add network delay. This paper asks two questions: can **CRDTs** serve as a foundation for collaboration in **peer-to-peer VR**, and how much latency does P2P save? The authors state that it is, to their knowledge, the first exploration of CRDTs in VR.

- **BrickSync.** A Unity prototype for **Meta Quest 3** in which users grab and build with shared virtual bricks, with hand tracking or controllers.
  - A WebSocket signalling server is used only for peer discovery. The authors acknowledge this departs from pure P2P.
  - CRDT updates then flow over ordered **WebRTC data channels**, with STUN for NAT traversal.
  - It runs with just two headsets, even without internet access.
- **From operation-based to state-based CRDTs.**
  - A first operation-based design used vector clocks over WebRTC's FIFO channels to apply operations in causal order. Reliable causal delivery beyond small groups would need group membership, and **non-commutative** operations such as rotations need special handling.
  - The authors then built the **MV-Transformer**, a state-based CRDT for a Unity object's Transform (position, rotation, scale). It includes a register of which replicas are holding the object.
  - It switches dynamically between a **local-space** mode, offset-based like PN-Counters, and a **world-space** last-writer-wins mode.
- **Findings.**
  - CRDTs made shared game state natural to build. The hard problems were P2P connectivity: semi-public networks, and WebRTC channels closing unexpectedly on the Quest.
  - How divergences are **presented to users** matters.
  - "Global rules", such as physics and other unauthored state changes, remain an open problem for serverless game engines.
- **Latency.** Average latency was about **50 ms with P2P**, against about **200 ms** through a remote server, a 75% reduction. The minimum was 18 ms with P2P, against 45 ms with WebSocket setups. The experiments cover two users, and the authors note that scalability is not yet addressed.

## Cite this paper for

- **CRDTs for game-state synchronization in peer-to-peer VR**, and a first exploration of CRDTs in VR.
- The **MV-Transformer**: a state-based CRDT for 3D object transforms, with switchable local-space (offset) and world-space (LWW) modes.
- Measured latency benefits of **local P2P** versus remote-server VR collaboration, and the practical obstacles of WebRTC on standalone headsets.

## Related papers (Carlos Baquero and co-authors)

- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018.
- [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). DAIS 2014.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
