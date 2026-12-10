---
layout: paper
title: "Brief Announcement: Semantics of Eventually Consistent Replicated Sets"
description: "Two-page DISC brief announcement proposing the Principle of Permutation Equivalence for specifying concurrent semantics of replicated sets, showing that several existing designs (e.g., the Dynamo shopping cart, C-Set) violate it, and presenting the OR-Set as a design that satisfies it with add-wins semantics."
authors: ["Annette Bieniusa", "Marek Zawirski", "Nuno Preguiça", "Marc Shapiro", "Carlos Baquero", "Valter Balegas", "Sérgio Duarte"]
venue: "Distributed Computing (DISC 2012)"
venue_type: conference
series: "LNCS 7611"
firstpage: 441
lastpage: 442
year: 2012
pub_date: "2012"
publisher: "Springer"
doi: "10.1007/978-3-642-33651-5_48"
open_copy_url: "https://inria.hal.science/hal-00769554"
open_copy_label: "Published version, deposited on HAL (hal-00769554). Its printed footer gives pp. 449–450; Springer's online metadata gives pp. 441–442."
keywords: ["replicated sets", "eventual consistency", "CRDT", "OR-Set", "add-wins", "permutation equivalence", "concurrency semantics", "observed-remove set"]
abstract_heading: "Opening (brief announcements have no abstract; quoted from the text)"
abstract: |
  This paper studies the semantics of sets under eventual consistency. The set is a pervasive data type, used either directly or as a component of more complex data types, such as maps or graphs. Eventual consistency of replicated data supports concurrent updates, reduces latency and improves fault tolerance, but forgoes strong consistency (e.g., linearisability). Accordingly, several cloud computing platforms implement eventually-consistent replicated sets. The sequential semantics of a set are well known, and are defined by individual updates, e.g., {true}add(e){e ∈ S} (in "{pre-condition} computation {post-condition}" notation), where S denotes its abstract state. However, the semantics of concurrent modifications is left underspecified or implementation-driven.
bibtex: |
  @inproceedings{BieniusaZPSBBD12,
    author    = {Annette Bieniusa and Marek Zawirski and Nuno M. Pregui{\c{c}}a and Marc Shapiro and Carlos Baquero and Valter Balegas and S{\'{e}}rgio Duarte},
    title     = {Brief Announcement: Semantics of Eventually Consistent Replicated Sets},
    booktitle = {Distributed Computing - 26th International Symposium, {DISC} 2012},
    series    = {Lecture Notes in Computer Science},
    volume    = {7611},
    pages     = {441--442},
    publisher = {Springer},
    year      = {2012},
    doi       = {10.1007/978-3-642-33651-5_48}
  }
---

## Summary

Cloud platforms implement **eventually consistent replicated sets**, and the set is also a building block of maps and graphs. The sequential semantics of a set are clear, but its behaviour under **concurrent** updates has usually been left underspecified or defined by whatever the implementation does. This two-page brief announcement is the published, peer-reviewed short version of the results in [An Optimized Conflict-free Replicated Set]({{ '/papers/optimized-conflict-free-replicated-set/' | relative_url }}).

- **Principle of Permutation Equivalence.** If all sequential permutations of some updates lead to equivalent states, then concurrent executions of those updates should lead to equivalent states too. The authors present it as a desirable design principle, not a strict requirement.
- **Consequence for sets.** The principle fixes the outcome of every concurrent pair of operations except **add(e) ∥ remove(e)**, whose sequential result depends on order. Any deterministic policy can resolve it: an error mark, **add-wins**, remove-wins, or last-writer-wins. Not all of these correspond to some sequential execution; for example, no sequential execution produces an error mark.
- **Existing designs violate it.** The **Amazon Dynamo shopping cart**, built on a read/write register, and **C-Set** are among the designs that break the principle.
- **OR-Set.** The Observed-Remove Set satisfies the principle with add-wins semantics. Hidden unique tokens distinguish different invocations of add, so a remove affects exactly the adds it has observed.

## Cite this paper for

- The **Principle of Permutation Equivalence** for specifying the concurrent semantics of replicated data types (peer-reviewed DISC 2012 version).
- The **semantics of concurrent add and remove** in replicated sets: add-wins, remove-wins, LWW and error mark.
- Showing that existing replicated set designs (Dynamo shopping cart, C-Set) violate permutation equivalence, while the **OR-Set** satisfies it.

## Related papers (Carlos Baquero and co-authors)

- [SwiftCloud: Fault-Tolerant Geo-Replication Integrated all the Way to the Client Machine]({{ '/papers/swiftcloud-geo-replication-client-machine/' | relative_url }}). SRDS Workshops 2014, a CRDT-based store that geo-replicates to client machines.
- [An Optimized Conflict-free Replicated Set]({{ '/papers/optimized-conflict-free-replicated-set/' | relative_url }}). INRIA RR-8083 / arXiv 2012, the full report, including the optimized OR-Set without tombstones.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [Eventually Consistent Register Revisited]({{ '/papers/eventually-consistent-register-revisited/' | relative_url }}). PaPoC 2016.
