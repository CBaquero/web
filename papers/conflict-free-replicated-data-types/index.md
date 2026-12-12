---
layout: paper
title: "Conflict-Free Replicated Data Types"
description: "The paper that defined CRDTs: replicated data types whose replicas converge without coordination, under Strong Eventual Consistency."
authors: ["Marc Shapiro", "Nuno Preguiça", "Carlos Baquero", "Marek Zawirski"]
venue: "Stabilization, Safety, and Security of Distributed Systems (SSS 2011)"
venue_type: conference
series: "Lecture Notes in Computer Science, vol. 6976"
firstpage: 386
lastpage: 400
year: 2011
pub_date: "2011/10"
publisher: "Springer"
doi: "10.1007/978-3-642-24550-3_29"
pdf: /pdf/shapiro2011-crdts-sss-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready version, October 2011)."
other_versions:
  - label: "Extended version with proofs: INRIA Research Report RR-7687 (HAL inria-00609399)"
    url: "https://hal.science/inria-00609399"
keywords: ["CRDT", "conflict-free replicated data types", "convergent replicated data types", "commutative replicated data types", "strong eventual consistency", "eventual consistency", "optimistic replication", "state-based CRDT", "operation-based CRDT", "CvRDT", "CmRDT", "join semilattice", "geo-replication", "large-scale distributed systems"]
abstract: |
  Replicating data under Eventual Consistency (EC) allows any replica to accept updates without remote synchronisation. This ensures performance and scalability in large-scale distributed systems (e.g., clouds). However, published EC approaches are ad-hoc and error-prone. Under a formal Strong Eventual Consistency (SEC) model, we study sufficient conditions for convergence. A data type that satisfies these conditions is called a Conflict-free Replicated Data Type (CRDT). Replicas of any CRDT are guaranteed to converge in a self-stabilising manner, despite any number of failures. This paper formalises two popular approaches (state- and operation-based) and their relevant sufficient conditions. We study a number of useful CRDTs, such as sets with clean semantics, supporting both add and remove operations, and consider in depth the more complex Graph data type. CRDT types can be composed to develop large-scale distributed applications, and have interesting theoretical properties.
bibtex: |
  @inproceedings{ShapiroPBZ11,
    author    = {Marc Shapiro and Nuno Pregui{\c{c}}a and Carlos Baquero and Marek Zawirski},
    title     = {Conflict-Free Replicated Data Types},
    booktitle = {Stabilization, Safety, and Security of Distributed Systems - 13th International Symposium, {SSS} 2011, Grenoble, France, October 10-12, 2011},
    editor    = {Xavier D{\'{e}}fago and Franck Petit and Vincent Villain},
    series    = {Lecture Notes in Computer Science},
    volume    = {6976},
    pages     = {386--400},
    publisher = {Springer},
    year      = {2011},
    doi       = {10.1007/978-3-642-24550-3_29}
  }
---

## Summary

Replicated systems that favour availability let any replica accept updates without coordinating with the others, and reconcile later. Before this paper, reconciliation was typically ad hoc and error-prone. Systems resolved conflicts with application-specific code, last-writer-wins rules or rollbacks.

This paper introduces **Conflict-free Replicated Data Types (CRDTs)**: data types designed so that replicas **provably converge** without any coordination. It defines **Strong Eventual Consistency (SEC)**: replicas that have received the same set of updates are in the same state, with no rollback or consensus required. It then gives simple sufficient conditions for SEC in the two standard replication styles:

- **State-based CRDTs (CvRDTs, convergent).** The states form a **join-semilattice**, updates only inflate the state, and replicas merge by taking the least upper bound. Merging is commutative, associative and idempotent, so states can be exchanged in any order, any number of times, over unreliable channels.
- **Operation-based CRDTs (CmRDTs, commutative).** Updates are broadcast as operations. With causal delivery, **concurrent operations commute**.

The paper shows that the two styles are **equivalent**: each can emulate the other. It also shows that SEC remains available under partitions, a counterpoint to the CAP trade-off, and that SEC is incomparable to sequential consistency. It then presents example designs (counters, registers, sets with add and remove, maps, logs) and examines in depth a **directed graph CRDT**, where removing arcs and vertices needs careful semantics.

The name "CRDT" and the SEC model introduced here became the standard vocabulary for coordination-free replication. They are used in geo-replicated databases, edge and mobile systems, and local-first collaborative editing.

## Cite this paper for

- The **definition of CRDTs** and of **Strong Eventual Consistency (SEC)**.
- The **state-based (CvRDT) and operation-based (CmRDT)** formulations, the semilattice and commutativity conditions for convergence, and their **equivalence**.
- **Coordination-free convergence** of replicated objects under eventual consistency.
- For a larger catalogue of CRDT designs (including the OR-Set), also cite the companion report: M. Shapiro, N. Preguiça, C. Baquero, M. Zawirski, *A comprehensive study of Convergent and Commutative Replicated Data Types*, INRIA Research Report RR-7506, 2011.

## Use in practice

CRDTs are used in production systems including the [Riak](https://www.infoq.com/news/2014/09/basho-riak-2.0) distributed database (Riak 2.0 data types), [Redis](https://docs.redislabs.com/latest/rs/references/developing-for-active-active/) Enterprise Active-Active databases, [Akka](https://doc.akka.io/docs/akka/current/typed/distributed-data.html) Distributed Data and Microsoft [Azure Cosmos DB](https://azure.microsoft.com/en-in/blog/azure-cosmos-db-pushing-the-frontier-of-globally-distributed-databases/). CRDTs are also the basis of collaborative-editing and local-first libraries such as [Automerge](https://automerge.org/docs/hello/) and [Yjs](https://docs.yjs.dev/). See also the community list of [CRDT implementations](https://crdt.tech/implementations).

For a history of what became of the idea, see the report [The Long Convergence: What Became of the CRDT Idea]({{ '/genealogies/00-crdt/' | relative_url }}).

## Related papers (Carlos Baquero and co-authors)

- [Specification of Convergent Abstract Data Types for Autonomous Mobile Computing]({{ '/papers/convergent-abstract-data-types-mobile-computing/' | relative_url }}). Technical report 1997, with Francisco Moura, an early formulation of convergent data types whose replicas form a join semi-lattice under autonomous fork and join.
- [Cache Merging as a Convergent Replicated State for Multi-Agent Latent Reasoning]({{ '/papers/cache-merging-convergent-latent-reasoning/' | relative_url }}). arXiv 2026, with Luís Brito, which applies state-based CRDTs to merging LLM agents' KV-cache state.
- [SwiftCloud: Fault-Tolerant Geo-Replication Integrated all the Way to the Client Machine]({{ '/papers/swiftcloud-geo-replication-client-machine/' | relative_url }}). SRDS Workshops 2014, a CRDT-based store that geo-replicates to client machines.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). State-based CRDTs that ship small deltas instead of full states.
- [An optimized conflict-free replicated set]({{ '/papers/optimized-conflict-free-replicated-set/' | relative_url }}). An efficient add-wins observed-remove set.
- [Efficient Synchronization of State-based CRDTs]({{ '/papers/efficient-synchronization-state-based-crdts/' | relative_url }}). ICDE 2019.
- [Making Operation-Based CRDTs Operation-Based]({{ '/papers/making-operation-based-crdts-operation-based/' | relative_url }}). DAIS 2014; extended as [Pure Operation-Based Replicated Data Types](https://arxiv.org/abs/1710.04469).
- [Conflict-free Replicated Data Types (encyclopedia entry)](https://arxiv.org/abs/1805.06358). Encyclopedia of Big Data Technologies, 2018.
