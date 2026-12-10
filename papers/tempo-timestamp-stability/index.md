---
layout: paper
title: "Efficient Replication via Timestamp Stability"
description: "Tempo: a leaderless state-machine replication protocol that orders commands by decentralized timestamps and executes them once stable, for full and partial replication."
authors: ["Vitor Enes", "Carlos Baquero", "Alexey Gotsman", "Pierre Sutra"]
venue: "Proceedings of the Sixteenth European Conference on Computer Systems (EuroSys '21)"
venue_type: conference
firstpage: 178
lastpage: 193
year: 2021
pub_date: "2021/04"
publisher: "ACM"
doi: "10.1145/3447786.3456236"
pdf: /pdf/enes2021-tempo-eurosys-authorversion.pdf
pdf_version: "Author's version (camera-ready, April 2021), posted for personal use with the ACM notice."
other_versions:
  - label: "Extended version with proofs: arXiv:2104.01142"
    url: "https://arxiv.org/abs/2104.01142"
keywords: ["Tempo", "state-machine replication", "SMR", "leaderless consensus", "geo-replication", "timestamp stability", "partial replication", "linearizability", "fault tolerance", "Paxos", "EPaxos", "Janus", "Atlas", "multi-shard transactions", "tail latency"]
abstract: |
  Modern web applications replicate their data across the globe and require strong consistency guarantees for their most critical data. These guarantees are usually provided via state-machine replication (SMR). Recent advances in SMR have focused on leaderless protocols, which improve the availability and performance of traditional Paxos-based solutions. We propose Tempo – a leaderless SMR protocol that, in comparison to prior solutions, achieves superior throughput and offers predictable performance even in contended workloads. To achieve these benefits, Tempo timestamps each application command and executes it only after the timestamp becomes stable, i.e., all commands with a lower timestamp are known. Both the timestamping and stability detection mechanisms are fully decentralized, thus obviating the need for a leader replica. Our protocol furthermore generalizes to partial replication settings, enabling scalability in highly parallel workloads. We evaluate the protocol in both real and simulated geo-distributed environments and demonstrate that it outperforms state-of-the-art alternatives.
bibtex: |
  @inproceedings{EnesBGS21,
    author    = {Vitor Enes and Carlos Baquero and Alexey Gotsman and Pierre Sutra},
    title     = {Efficient Replication via Timestamp Stability},
    booktitle = {EuroSys '21: Sixteenth European Conference on Computer Systems},
    pages     = {178--193},
    publisher = {{ACM}},
    year      = {2021},
    doi       = {10.1145/3447786.3456236}
  }
---

## Summary

Geo-replicated services use **state-machine replication (SMR)** to get strong consistency (linearizability). Classic Paxos- or Raft-style SMR funnels everything through a **leader**, which becomes a bottleneck and adds latency for distant clients. **Leaderless** protocols such as EPaxos let any replica coordinate a command, but their ordering mechanisms have drawbacks:

- protocols that track **explicit dependencies** between commands can build arbitrarily long dependency chains, giving unpredictable performance and high tail latency under contention;
- protocols that contact **every replica** on the critical path run at the speed of the slowest one.

These problems carry over to **partial replication**, where commands span several shards.

**Tempo** orders commands by **scalar timestamps** and executes a command only once its **timestamp is stable**, meaning all commands with lower timestamps are known.

- **Timestamping.** Each process keeps a local clock. A client sends its command to the nearest process, which coordinates it by collecting timestamp proposals from a quorum and taking the maximum. If enough of the quorum agree, the timestamp is decided in **one round trip (fast path)**. Otherwise, one more round persists it (slow path).
- **Stability detection.** Replicas announce which timestamp ranges they have used up, via "promises" piggy-backed on normal messages. A replica can then tell when no command can still get a lower timestamp. This is fully decentralized, and often a timestamp is stable as soon as it is decided.
- **Partial replication.** A command's timestamp is the maximum over the timestamps computed for each partition it accesses, so Tempo extends naturally to multi-shard commands.

Tempo guarantees progress under synchrony without contacting all replicas and keeps tail latency low under contention. In a simulator, a cluster and multiple Amazon EC2 regions, it improved throughput over existing SMR protocols by **1.8–5.1×** and cut tail latency relative to earlier leaderless protocols by an order of magnitude. Under partial replication it outperformed Janus by **1.2–16×**.

## Cite this paper for

- **Tempo**, leaderless state-machine replication based on **decentralized timestamping and timestamp stability detection**.
- Leaderless SMR with **predictable performance and low tail latency under contention**, avoiding explicit dependency graphs.
- **Leaderless SMR for partial replication** (multi-partition commands, transactions), compared with Janus and EPaxos.
- Fast-path/slow-path timestamp agreement with flexible quorums in **geo-replicated** settings.

## Use in practice

- **Apache Cassandra's Accord protocol.** The [CEP-15 whitepaper](https://cwiki.apache.org/confluence/download/attachments/188744725/Accord.pdf?version=1&modificationDate=1630847737000&api=v2) describing Accord, the leaderless transaction protocol behind Cassandra's multi-shard transactions, builds on the timestamp-proposal approach of protocols such as Caesar and Tempo, discusses Tempo and Atlas (both cited) as prior timestamp-based leaderless protocols, and positions Accord as improving on them (for example, by not needing Tempo's periodic broadcasts for timestamp stability). Cassandra 6.0 [introduces Accord-based multi-shard transactions](https://cassandra.apache.org/_/events/20261011-community-over-code-glasgow.html).
- **Implementation**: Tempo is implemented in Rust in [fantoch](https://github.com/vitorenesduarte/fantoch), the authors' framework for evaluating planet-scale consensus protocols, which also includes Atlas, EPaxos, Janus, FPaxos and Caesar.

## Related papers (Carlos Baquero and co-authors)

- [State-Machine Replication for Planet-Scale Systems]({{ '/papers/atlas-planet-scale-smr/' | relative_url }}). EuroSys 2020, the Atlas protocol.
- [Efficient Synchronization of State-based CRDTs]({{ '/papers/efficient-synchronization-state-based-crdts/' | relative_url }}). ICDE 2019.
