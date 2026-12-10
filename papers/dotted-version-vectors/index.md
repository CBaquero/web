---
layout: paper
title: "Scalable and Accurate Causality Tracking for Eventually Consistent Stores"
description: "Dotted Version Vectors (DVV) and DVV Sets: accurate, scalable causality tracking for Dynamo-style key-value stores, adopted in Riak."
authors: ["Paulo Sérgio Almeida", "Carlos Baquero", "Ricardo Gonçalves", "Nuno Preguiça", "Victor Fonte"]
venue: "Distributed Applications and Interoperable Systems (DAIS 2014)"
venue_type: conference
series: "Lecture Notes in Computer Science, vol. 8460"
firstpage: 67
lastpage: 81
year: 2014
pub_date: "2014/06"
publisher: "Springer"
doi: "10.1007/978-3-662-43352-2_6"
pdf: /pdf/almeida2014-dotted-version-vectors-dais-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready version, March 2014)."
other_versions:
  - label: "Earlier technical report: Dotted Version Vectors: Logical Clocks for Optimistic Replication (arXiv:1011.5808, 2010)"
    url: "https://arxiv.org/abs/1011.5808"
keywords: ["dotted version vectors", "DVV", "DVV sets", "dvvset", "version vectors", "vector clocks", "causality tracking", "logical clocks", "eventual consistency", "optimistic replication", "key-value store", "Dynamo", "Riak", "siblings", "sibling explosion", "false conflicts", "concurrent updates"]
abstract: |
  In cloud computing environments, data storage systems often rely on optimistic replication to provide good performance and availability even in the presence of failures or network partitions. In this scenario, it is important to be able to accurately and efficiently identify updates executed concurrently. Current approaches to causality tracking in optimistic replication have problems with concurrent updates: they either (1) do not scale, as they require replicas to maintain information that grows linearly with the number of writes or unique clients; (2) lose information about causality, either by removing entries from client-id based version vectors or using server-id based version vectors, which cause false conflicts. We propose a new logical clock mechanism and a logical clock framework that together support a traditional key-value store API, while capturing causality in an accurate and scalable way, avoiding false conflicts. It maintains concise information per data replica, only linear on the number of replica servers, and allows data replicas to be compared and merged linear with the number of replica servers and versions.
bibtex: |
  @inproceedings{AlmeidaBGPF14,
    author    = {Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Ricardo Gon{\c{c}}alves and Nuno Pregui{\c{c}}a and Victor Fonte},
    title     = {Scalable and Accurate Causality Tracking for Eventually Consistent Stores},
    booktitle = {Distributed Applications and Interoperable Systems - 14th {IFIP} {WG} 6.1 International Conference, {DAIS} 2014},
    editor    = {Kostas Magoutis and Peter Pietzuch},
    series    = {Lecture Notes in Computer Science},
    volume    = {8460},
    pages     = {67--81},
    publisher = {Springer},
    year      = {2014},
    doi       = {10.1007/978-3-662-43352-2_6}
  }
---

## Summary

Dynamo-style key-value stores such as Riak, Cassandra and Dynamo itself stay writable during failures and partitions, so the same key can receive **concurrent updates** that must be kept as **siblings** until they are reconciled. To do this correctly, the store must tell whether one version supersedes another or whether they are concurrent. The usual mechanisms each fail in some way:

- **last-writer-wins** silently loses updates;
- **causal histories** and **version vectors with client ids** are accurate but grow with the number of writes or clients;
- **version vectors with server ids** are compact but cannot tell apart concurrent writes coordinated by the same server. This causes **false conflicts** and, in practice, **sibling explosion**.

**Dotted Version Vectors (DVV)** fix this by **separating the identifier of the new write, the "dot", from its causal past**. A DVV is a pair *(dot, version vector)*: the dot *(server id, counter)* uniquely names the write, and the vector summarizes what the client had already seen when it wrote. The clock stays linear in the number of **replica servers**, not clients or writes, yet captures causality exactly. As a bonus, checking whether one clock is in another's past takes constant time.

The paper also introduces **DVV Sets (DVVS)**, a single compact structure that represents a whole set of concurrent siblings with their causal information. Its size does not grow with the number of siblings, and comparing or synchronizing two replicas of a key is linear in the number of siblings rather than quadratic. It defines a general framework of clock operations for Dynamo-style `get`/`put` with an opaque context, and implements both DVV and DVVS within it.

In an experiment on Riak, two clients writing alternately to the same key produced 100 siblings after 100 writes with server-id version vectors, but only 2 siblings (the true concurrent writes) with DVV Sets.

## Cite this paper for

- **Dotted Version Vectors (DVV)** and **DVV Sets**: logical clocks for key-value stores and other eventually consistent replicated stores.
- Accurate causality tracking with **server-id based clocks**, avoiding **false conflicts** and **sibling explosion**, without per-client entries.
- The idea of **separating a write's unique identifier (dot) from its causal past**, later used in dot stores, causal contexts and optimized CRDTs.
- A **framework of logical clock operations** for Dynamo-style `get`/`put`-with-context APIs.

For the original description of DVV (2010), you can also cite the technical report [arXiv:1011.5808](https://arxiv.org/abs/1011.5808).

## Use in practice

- **Riak KV** adopted dotted version vectors to fix sibling explosion. They are controlled by the [`dvv_enabled` bucket property](https://docs.riak.com/riak/kv/2.2.3/learn/concepts/causal-context), which defaults to on for custom bucket types. Riak's engineering blog post [Vector Clocks Revisited Part 2: Dotted Version Vectors](https://riak.com/posts/technical/vector-clocks-revisited-part-2-dotted-version-vectors/) explains the change.
- **Reference implementation**: Erlang implementations of DVV and DVV Sets are at [ricardobcl/Dotted-Version-Vectors](https://github.com/ricardobcl/Dotted-Version-Vectors).

## Related papers (Carlos Baquero and co-authors)

- [Bounded Version Vectors]({{ '/papers/bounded-version-vectors/' | relative_url }}). DISC 2004.
- [Interval Tree Clocks: A Logical Clock for Dynamic Systems]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). Uses dots and causal contexts to build optimized CRDTs.
- [Concise Server-Wide Causality Management for Eventually Consistent Data Stores]({{ '/papers/concise-server-wide-causality-management/' | relative_url }}). DAIS 2015, server-wide clocks that build on DVV.
- [DottedDB: Anti-Entropy without Merkle Trees, Deletes without Tombstones]({{ '/papers/dotteddb/' | relative_url }}). SRDS 2017.
- [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}). Communications of the ACM, 2016.
