---
layout: paper
title: "Causality in Autonomous Mobile Systems"
description: "Vector clocks and version vectors assume a known set of process or replica identities, which fails when mobile nodes and data replicas are created, duplicated and merged freely. The paper defines causality over data instances with internal, duplication and combination events, and gives a time-stamping scheme whose identifiers need no global coordination: binary strings extended with 0 or 1 on duplication and 3 on combination, plus a set of combined pairs. It is an early precursor of version stamps and interval tree clocks."
authors: ["Carlos Baquero", "Francisco Moura"]
venue: "Third European Research Seminar on Advances in Distributed Systems (ERSADS 1999)"
venue_type: conference
year: 1999
pub_date: "1999/04"
pdf: /pdf/baquero1999-causality-autonomous-mobile-ersads-authorversion.pdf
pdf_version: "Authors' version (the copy formerly on Carlos Baquero's university homepage, regenerated from its PostScript). ERSADS was a research seminar held in Madeira, Portugal, in April 1999, organised by the Broadcast network and EPFL-LSE. The paper has no DOI."
keywords: ["causality", "logical clocks", "vector clocks", "version vectors", "mobile computing", "dynamic identities", "fork and join", "version stamps", "partial order", "time-stamping"]
abstract: |
  The analysis of causal relations among events in a distributed computation plays a central role in distributed systems modeling. Existing models for causal time-stamping are based on a known set of entities, either processes or data repositories, where events can occur. The advent of mobile computing settings that stimulate cooperation among arbitrary groups of nodes, possibly in isolation, precludes the use of a pre-established set of entity identifiers. Addressing this problem, the article proposes a causality definition and a time-stamping model that allows the analysis of those environments, while retaining compatibility with the classic causality model.
bibtex: |
  @inproceedings{BaqueroM99ersads,
    author    = {Carlos Baquero and Francisco Moura},
    title     = {Causality in Autonomous Mobile Systems},
    booktitle = {Third European Research Seminar on Advances in Distributed Systems ({ERSADS})},
    address   = {Madeira, Portugal},
    month     = apr,
    year      = {1999}
  }
---

## Summary

**Vector clocks** and **version vectors** depend on a known set of identities: process ids, replica ids, or at least a fixed set of names in an associative array. In autonomous mobile settings these assumptions fail:
- participants can be created by **duplication in isolation**, with no way to assign unique ids centrally;
- the line between messages and state blurs, as in iCalendar, where a scheduling message has the same structure as the stored event;
- epidemic, persistent messaging lets messages themselves be **replicated and combined**.

- **A data-driven view of causality.** Lamport's model allows only internal events, sends and receives over a fixed set of processes, and messages that are never copied or merged. The paper instead relates **data instances**, with three kinds of event:
  - **internal** events change an instance;
  - **duplication** events derive two instances from one;
  - **combination** events merge two instances into one.
- **Autonomous causality.** Causality is defined as a partial order over these events. Classic Lamport causality is a special case: a send is a duplication into a process instance and a message instance, and a receive is a combination of the two.
- **Time-stamps without global identities.** Each time-stamp is a triple (I, N, Eq):
  - I is an identifier built from the symbols {0, 1, 3}. Duplication appends 0 or 1, and combination appends 3 to one parent's identifier.
  - N is a counter of events within the instance.
  - Eq is the set of identifier pairs that have been combined in the past.
- **Comparing time-stamps.** Ancestor identifiers are reconstructed recursively from the prefixes of I and the pairs in Eq. Any two time-stamps can thus be compared **locally**, like vector time-stamps, with no need to inspect other time-stamps.
- **Limitations.** The authors note that the time-stamps can need considerable state. They point to compression and aggregation at merge points as future work, and leave minimality open.

## Cite this paper for

- **Causality over data instances with duplication and combination** (fork and join) instead of a fixed set of processes, which generalizes Lamport causality to autonomous mobile and epidemic settings.
- **Decentralized identifiers for causality tracking**: binary strings extended on fork, with join records, so that no global id assignment is needed. This is an early form of the ideas developed in **version stamps** (2002) and **interval tree clocks** (2008).

## Related papers (Carlos Baquero and co-authors)

- [Towards Efficient Time-stamping for Autonomous Versioning]({{ '/papers/time-stamping-autonomous-versioning/' | relative_url }}). EPCM'99, with Paulo Sérgio Almeida, an early sketch of decentralized versioning in which forks and joins refine and sum boolean expressions that simplify on convergence.
- [Specification of Convergent Abstract Data Types for Autonomous Mobile Computing]({{ '/papers/convergent-abstract-data-types-mobile-computing/' | relative_url }}). Technical report 1997, with Francisco Moura, an early formulation of convergent data types whose replicas form a join semi-lattice under autonomous fork and join.
- [Indirect Calls: Remote Invocations on Loosely Coupled Systems]({{ '/papers/indirect-calls-loosely-coupled-systems/' | relative_url }}). Technical report 1996, earlier work by the author on one-way invocations carried between intermittently connected machines.
- [Panasync: Dependency Tracking among File Copies]({{ '/papers/panasync-dependency-tracking-file-copies/' | relative_url }}). ACM SIGOPS EW 2000, which applies autonomous causality to tracking file copies.
- [Version Stamps — Decentralized Version Vectors]({{ '/papers/version-stamps/' | relative_url }}). ICDCS 2002, which develops decentralized fork and join identities into a full mechanism.
- [Interval Tree Clocks: A Logical Clock for Dynamic Systems]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008, the later fork-event-join model with compact identities.
- [Improving Causality Logging in Mobile Computing Networks]({{ '/papers/improving-causality-logging-mobile-networks/' | relative_url }}). MC2R 1998, earlier work on causality logging in mobile networks.
- [Using Structural Characteristics for Autonomous Operation]({{ '/papers/structural-characteristics-autonomous-operation/' | relative_url }}). ACM OSR 1999, on autonomous operation of mobile replicas.
