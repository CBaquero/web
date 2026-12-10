---
layout: paper
title: "An Optimized Conflict-free Replicated Set"
description: "The Optimized OR-Set: an add-wins observed-remove set CRDT that removes elements immediately, with no tombstones, using a version vector and per-element unique tags."
authors: ["Annette Bieniusa", "Marek Zawirski", "Nuno Preguiça", "Marc Shapiro", "Carlos Baquero", "Valter Balegas", "Sérgio Duarte"]
venue: "INRIA Research Report RR-8083 (also arXiv:1210.3368)"
venue_type: preprint
report_type: "Technical report"
year: 2012
pub_date: "2012/10"
publisher: "INRIA"
report_number: "RR-8083"
arxiv_id: "1210.3368"
doi: "10.48550/arXiv.1210.3368"
pdf: /pdf/bieniusa2012-optimized-or-set-inria-rr8083.pdf
pdf_version: "INRIA Research Report RR-8083, October 2012 (identical in content to arXiv v1)."
other_versions:
  - label: "arXiv abstract page: arXiv:1210.3368"
    url: "https://arxiv.org/abs/1210.3368"
  - label: "HAL record: hal-00738680"
    url: "https://inria.hal.science/hal-00738680"
keywords: ["OR-Set", "observed-remove set", "optimized OR-Set", "ORSWOT", "CRDT", "conflict-free replicated data types", "add-wins set", "tombstones", "version vectors", "dots", "eventual consistency", "strong eventual consistency", "permutation equivalence", "replicated sets"]
abstract: |
  Eventual consistency of replicated data supports concurrent updates, reduces latency and improves fault tolerance, but forgoes strong consistency. Accordingly, several cloud computing platforms implement eventually-consistent data types. The set is a widespread and useful abstraction, and many replicated set designs have been proposed. We present a reasoning abstraction, permutation equivalence, that systematizes the characterization of the expected concurrency semantics of concurrent types. Under this framework we present one of the existing conflict-free replicated data types, Observed-Remove Set. Furthermore, in order to decrease the size of meta-data, we propose a new optimization to avoid tombstones. This approach that can be transposed to other data types, such as maps, graphs or sequences.
bibtex: |
  @techreport{BieniusaZPSBBD12,
    author      = {Annette Bieniusa and Marek Zawirski and Nuno Pregui{\c{c}}a and Marc Shapiro and Carlos Baquero and Valter Balegas and S{\'{e}}rgio Duarte},
    title       = {An Optimized Conflict-free Replicated Set},
    institution = {INRIA},
    type        = {Research Report},
    number      = {RR-8083},
    year        = {2012},
    month       = oct,
    eprint      = {1210.3368},
    archivePrefix = {arXiv},
    url         = {https://arxiv.org/abs/1210.3368}
  }
---

## Summary

Replicated **sets** are among the most widely used eventually consistent data types, and many designs have been proposed. This report makes two contributions.

**Permutation equivalence.** It states a principle for specifying how a replicated data type should behave under concurrency: *if all sequential permutations of some updates lead to equivalent states, then concurrent executions of those updates should lead to the same state*. For sets, this fixes the outcome of every concurrent pair except add(e) ∥ remove(e), which must be resolved by a policy such as add-wins. The report shows that several existing replicated set designs (the Dynamo shopping cart, C-Set and others) violate the principle. It then presents the **Observed-Remove Set (OR-Set)**, the **add-wins** set CRDT, in which a concurrent add wins over a remove.

**Optimized OR-Set (no tombstones).** The basic OR-Set tags every add with a unique identifier and records removed identifiers as **tombstones**, so its state grows with the number of operations. The **Optimized OR-Set** removes elements **immediately**:

- Each replica keeps a **version vector** summarizing every unique identifier (*counter, replica*) it has observed. Each element present in the set keeps the identifiers of its adds.
- When merging, an element present in one replica but absent from the other is kept only if the other replica's version vector has **not** yet seen its identifier. If it has, the element was removed there. The vector therefore replaces tombstones.
- **Repeated adds are coalesced**: for each element and source replica only the latest add's identifier is kept.

The state size drops to **O(\|elements\| · n + n)** for *n* replicas, and to O(\|elements\| + n) in the common case. The technique carries over to other CRDTs where elements are added and removed, such as maps, graphs and sequences. Riak's implementation of this design is called **ORSWOT** (Observe Remove Set WithOut Tombstones).

## Cite this paper for

- The **Optimized OR-Set** (OR-Set without tombstones, **ORSWOT**): an add-wins set CRDT that discards removed elements immediately.
- Replacing **tombstones with a version vector** (causal context) in CRDTs, and coalescing repeated adds.
- **Permutation equivalence** as a principle for specifying the concurrent semantics of replicated data types.
- A comparison of **replicated set semantics** (add-wins, observed-remove, C-Set, 2P-Set and others).

## Use in practice

- **Riak**: Basho's [riak_dt](https://github.com/basho/riak_dt/blob/develop/src/riak_dt_orswot.erl) library implements `riak_dt_orswot`, a tombstone-less observed-remove set, and cites this paper as a reference. Riak KV uses `riak_dt_orswot` as its [set data type](https://github.com/basho/riak_kv/blob/develop/include/riak_kv_types.hrl).
- **Akka Distributed Data**: Akka's [`ORSet`](https://github.com/akka/akka/blob/main/akka-distributed-data/src/main/scala/akka/cluster/ddata/ORSet.scala) says its design is the one described in this paper, with the implementation inspired by `riak_dt_orswot`. The same `ORSet` and reference are in [Apache Pekko](https://github.com/apache/pekko/blob/main/distributed-data/src/main/scala/org/apache/pekko/cluster/ddata/ORSet.scala), the open-source fork of Akka.
- **Collabs**: the [Collabs](https://github.com/composablesys/collabs) collaborative-data library implements `CValueSet` as an add-wins (observed-remove) set, and its [algorithms page](https://github.com/composablesys/collabs/blob/master/docs/src/further_info/algorithms.md) cites this report for it.

## Related papers (Carlos Baquero and co-authors)

- [Eventually Consistent Register Revisited]({{ '/papers/eventually-consistent-register-revisited/' | relative_url }}). PaPoC 2016, which applies the same compact causality metadata to registers.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [Brief Announcement: Semantics of Eventually Consistent Replicated Sets]({{ '/papers/semantics-eventually-consistent-replicated-sets/' | relative_url }}). DISC 2012, the peer-reviewed short version.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). JPDC 2018, which generalizes the tombstone-free design with dot stores and causal contexts.
- [Dotted Version Vectors]({{ '/papers/dotted-version-vectors/' | relative_url }}). DAIS 2014.
