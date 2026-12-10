---
layout: paper
title: "State-Machine Replication for Planet-Scale Systems"
description: "Atlas: a leaderless state-machine replication protocol whose fast quorums shrink with the number of tolerated failures, so latency improves as sites are added near clients."
authors: ["Vitor Enes", "Carlos Baquero", "Tuanir França Rezende", "Alexey Gotsman", "Matthieu Perrin", "Pierre Sutra"]
venue: "Proceedings of the Fifteenth European Conference on Computer Systems (EuroSys '20)"
venue_type: conference
firstpage: 1
lastpage: 15
year: 2020
pub_date: "2020/04"
publisher: "ACM"
doi: "10.1145/3342195.3387543"
pdf: /pdf/enes2020-atlas-eurosys-authorversion.pdf
pdf_version: "Author's version (camera-ready, March 2020), posted for personal use with the ACM notice."
other_versions:
  - label: "Extended version with proofs: arXiv:2003.11789"
    url: "https://arxiv.org/abs/2003.11789"
keywords: ["Atlas", "state-machine replication", "SMR", "leaderless consensus", "geo-replication", "planet-scale systems", "fast quorums", "flexible quorums", "EPaxos", "Flexible Paxos", "Mencius", "commutativity", "failure recovery", "linearizable reads", "fault tolerance"]
abstract: |
  Online applications now routinely replicate their data at multiple sites around the world. In this paper we present Atlas, the first state-machine replication protocol tailored for such planet-scale systems. Atlas does not rely on a distinguished leader, so clients enjoy the same quality of service independently of their geographical locations. Furthermore, client-perceived latency improves as we add sites closer to clients. To achieve this, Atlas minimizes the size of its quorums using an observation that concurrent data center failures are rare. It also processes a high percentage of accesses in a single round trip, even when these conflict. We experimentally demonstrate that Atlas consistently outperforms state-of-the-art protocols in planet-scale scenarios. In particular, Atlas is up to two times faster than Flexible Paxos with identical failure assumptions, and more than doubles the performance of Egalitarian Paxos in the YCSB benchmark.
bibtex: |
  @inproceedings{EnesBRGPS20,
    author    = {Vitor Enes and Carlos Baquero and Tuanir Fran{\c{c}}a Rezende and Alexey Gotsman and Matthieu Perrin and Pierre Sutra},
    title     = {State-Machine Replication for Planet-Scale Systems},
    booktitle = {EuroSys '20: Fifteenth European Conference on Computer Systems},
    pages     = {1--15},
    publisher = {{ACM}},
    year      = {2020},
    doi       = {10.1145/3342195.3387543}
  }
---

## Summary

Classic **state-machine replication (SMR)** protocols such as Paxos and Raft tolerate the failure of any minority of sites, so 13 data centers would tolerate 6 simultaneous failures. They also route commands through a **leader**, which hurts clients far from it. In geo-distributed deployments, concurrent data-center failures are rare, and practitioners typically plan for 1 or 2. That much fault tolerance makes quorums, and therefore latency, unnecessarily large.

**Atlas** is a **leaderless** SMR protocol in which the number of tolerated site failures ***f*** is chosen independently of the number of sites ***n***. It trades unneeded fault tolerance for scalability:

- **Small fast quorums.** Like EPaxos, a command is coordinated by the replica closest to the client and ordered by **dependencies** on conflicting (non-commuting) commands. Its fast path takes **one round trip**, using a fast quorum of **⌊n/2⌋ + f** replicas instead of the ≈3n/4 of EPaxos or 2n/3 of Generalized Paxos. With small *f*, adding sites closer to clients makes the protocol **faster**. If more than *f* sites fail, Atlas only blocks: safety is never violated.
- **A more permissive fast path.** Atlas can take the fast path even when **conflicting commands are submitted concurrently**, which earlier protocols do not allow. With *f* = 1 it **always** takes the fast path, and its fast quorum is a plain majority.
- **Simpler recovery.** It has a failure-recovery protocol significantly simpler than those of earlier leaderless protocols, proved correct, plus an optimization that speeds up **linearizable reads**.

On Google Cloud Platform with 3 to 13 sites worldwide, client-perceived latency almost halves going from 3 to 13 sites. Atlas is up to **2× faster than Flexible Paxos** with the same failure assumptions (*f* = 1, 2), and more than **doubles the performance of EPaxos** on mixed YCSB workloads.

## Cite this paper for

- **Atlas**, leaderless state-machine replication for **planet-scale (geo-distributed) systems**.
- Choosing the number of tolerated failures **f independently of n** to obtain **fast quorums of size ⌊n/2⌋ + f**, so latency improves as sites are added.
- A leaderless **fast path that tolerates concurrent conflicting commands**, and a simpler, proved-correct recovery protocol.
- Comparisons of leaderless SMR with **EPaxos, Flexible Paxos and Mencius** in wide-area deployments.

## Use in practice

- **Apache Cassandra's Accord protocol.** The [CEP-15 whitepaper](https://cwiki.apache.org/confluence/download/attachments/188744725/Accord.pdf?version=1&modificationDate=1630847737000&api=v2) describing Accord, the leaderless transaction protocol behind Cassandra's multi-shard transactions, cites Atlas as prior work. It groups Atlas with Caesar as answers to EPaxos's poor performance under contention, compares Accord's ordering of non-commutative commands with Atlas, and notes that Atlas, Tempo and Fast Flexible Paxos use flexible quorums to trade failure tolerance for steady-state performance. Cassandra 6.0 [introduces Accord-based multi-shard transactions](https://cassandra.apache.org/_/events/20261011-community-over-code-glasgow.html).
- **Implementation**: besides the Erlang/Java prototype used in the paper's evaluation, Atlas is implemented in Rust in [fantoch](https://github.com/vitorenesduarte/fantoch), the authors' framework for evaluating planet-scale consensus protocols.

## Related papers (Carlos Baquero and co-authors)

- [Efficient Replication via Timestamp Stability]({{ '/papers/tempo-timestamp-stability/' | relative_url }}). EuroSys 2021, the Tempo protocol, which follows on from Atlas.
