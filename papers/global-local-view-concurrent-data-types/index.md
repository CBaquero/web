---
layout: paper
title: "Global-Local View: Scalable Consistency for Concurrent Data Types"
description: "A shared-memory concurrency model in which each thread updates a private local view of a shared object without synchronization, and makes its updates visible by merging with a global view. This gives mergeable data types (weak updates and merge only) and hybrid mergeable data types (weak and strong, linearizable, operations). Examples are counters and queues, including a variant that avoids overshooting a target count and a fit with work-stealing queues. They scale far better than linearizable versions: a mergeable counter scales linearly, and lock-free mergeable queues speed up breadth-first graph traversal almost linearly up to 16 threads."
authors: ["Deepthi Akkoorath", "José Brandão", "Annette Bieniusa", "Carlos Baquero"]
venue: "Euro-Par 2018: Parallel Processing"
venue_type: conference
series: "Lecture Notes in Computer Science"
volume: 11014
firstpage: 492
lastpage: 504
year: 2018
pub_date: "2018/08"
publisher: "Springer"
doi: "10.1007/978-3-319-96983-1_35"
pdf: /pdf/akkoorath2018-global-local-view-europar-submitted.pdf
pdf_version: "Authors' submitted version (February 2018), before peer review, with a notice. The final published version (13 pages) differs; no open copy of the camera-ready is available."
other_versions:
  - label: "Earlier preprint on arXiv (1705.03704, May 2017), also in the INESC TEC repository"
    url: "https://arxiv.org/abs/1705.03704"
keywords: ["concurrent data types", "shared memory", "multi-core", "linearizability", "relaxed consistency", "mergeable data types", "CRDTs", "concurrent queues", "concurrent counters", "scalability"]
abstract: |
  Concurrent linearizable access to shared objects can be prohibitively expensive in a high contention workload. Many applications apply ad-hoc techniques to eliminate the need for synchronous atomic updates, which may result in non-linearizable implementations. We propose a new model which leverages such patterns for concurrent access to objects in a shared memory system. In this model, each thread maintains different views on the shared object: a thread-local view and a global view. As the thread-local view is not shared, it can be updated without incurring synchronization costs. These local updates become visible to other threads only after the thread-local view is merged with the global view. This enables better performance at the expense of linearizability. We discuss the design of several datatypes and evaluate their performance and scalability compared to linearizable implementations.
bibtex: |
  @inproceedings{AkkoorathBBB18,
    author    = {Deepthi Devaki Akkoorath and Jos{\'{e}} Brand{\~{a}}o and Annette Bieniusa and Carlos Baquero},
    title     = {Global-Local View: Scalable Consistency for Concurrent Data Types},
    booktitle = {Euro-Par 2018: Parallel Processing, 24th International Conference on Parallel and Distributed Computing},
    series    = {Lecture Notes in Computer Science},
    volume    = {11014},
    pages     = {492--504},
    publisher = {Springer},
    year      = {2018},
    doi       = {10.1007/978-3-319-96983-1_35}
  }
---

## Summary

Linearizable shared objects are expensive under high contention, and practitioners already work around this with ad hoc relaxations. ZeroMQ, for example, batches enqueues because only the order of each thread's own messages matters. A shared counter, similarly, only needs every increment to be counted eventually. The paper turns such patterns into a programming model.

- **The global-local view model.** Each shared object has a **global view**, shared by all threads, and a private **thread-local view** for each thread.
  - **Weak updates** apply to the local view without synchronization.
  - A two-way **merge** publishes local updates to the global view and brings in other threads' updates, using a type-specific merge to resolve conflicts.
  - **Strong operations** act on the global view atomically, for cases that need them, such as a dequeue that must remove an item exactly once.
  - **Mergeable data types** offer only weak operations and merge. **Hybrid mergeable data types** offer both weak and strong operations, which places them anywhere between sequential and purely mergeable semantics.
- **Data types.**
  - A **mergeable counter**.
  - A **hybrid counter** that switches from weak to strong increments near a target. Once a thread detects it is close, a barrier makes all threads switch, so the count never overshoots.
  - A **hybrid mergeable queue**: weak, batched enqueues and strong dequeues.
  - Work-stealing queues, as in Cilk, fit the model naturally.
- **Relation to CRDTs.** The model is related to CRDTs, but merges happen synchronously on the global view, so CRDT-style state such as per-thread maps makes merges too costly. In the evaluation, a G-counter built from a map scales poorly.
- **Evaluation.** A counter in C++ and queues in Java, on a 12-core machine with 2 NUMA nodes.
  - The **mergeable counter scales linearly** with threads and with the merge interval, with a small overshoot; the atomic counter shows no speedup. The overshoot-free hybrid counter performs almost the same.
  - **Mergeable queues**, lock-based and lock-free, beat their linearizable counterparts based on Michael and Scott's algorithms.
  - In parallel **breadth-first traversal** of a graph with 2×10⁶ vertices and 2×10⁷ edges, the lock-free mergeable queue speeds up almost linearly to 16 threads.

## Cite this paper for

- **The global-local view model** for shared-memory concurrency: unsynchronized thread-local updates plus explicit merges with a global view, trading linearizability for scalability.
- **Mergeable and hybrid mergeable data types**, combining weak, mergeable operations and strong, linearizable ones in a single object.
- **Evidence that CRDT-style designs carry over to multi-core only with cheap merges**: synchronous merges on the global view make per-thread maps costly.

## Related papers (Carlos Baquero and co-authors)

- [Multi-view Data Types for Scalable Concurrency in the Multi-core Era]({{ '/papers/multi-view-data-types-multicore/' | relative_url }}). PMLDC 2017, the earlier talk abstract that introduced the idea.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011, the CRDT model whose mergeable designs this paper adapts to shared memory.
