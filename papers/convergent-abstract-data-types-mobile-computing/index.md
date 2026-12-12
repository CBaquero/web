---
layout: paper
title: "Specification of Convergent Abstract Data Types for Autonomous Mobile Computing"
description: "Technical report (University of Minho, October 1997) defining replicated data types for unconstrained mobile environments. Replicas can be created (Init), forked and joined autonomously, using only pair-wise communication, and must still converge. Each type defines a partial order on replica states (Leq), and Join must compute the least upper bound, so replica states form a join semi-lattice and joins are idempotent, commutative and associative. Composable components are specified in the SETS calculus: Basic and Const, a grow-only set (IncSet), an add/erase set kept as two sets (IncDecSet), constant sequences (ConstSeq, products of semi-lattices), a grow-only map with component values (IncMap), and a counter (IncNat) that tags increments with identifiers split on fork so rejoins do not double-count. An appendix sketches the correctness check for IncSet. An early formulation of what are now called state-based CRDTs."
authors: ["Carlos Baquero", "Francisco Moura"]
venue: "Technical report, Distributed Systems Group, Departamento de Informática, Universidade do Minho"
venue_type: preprint
report_type: "Technical report"
year: 1997
pub_date: "1997/10/02"
publisher: "Universidade do Minho"
pdf: /pdf/baquero1997-convergent-adts-autonomous-mobile-techreport.pdf
pdf_version: "Authors' technical report dated 2 October 1997 (some citations date it May 1997), re-distilled from the original PostScript so the text is searchable (the fi and fl ligatures and some mathematical symbols drop out of extracted text)."
keywords: ["convergent replicated data types", "CRDT", "state-based CRDT", "join semi-lattice", "eventual consistency", "mobile computing", "autonomous replication", "fork and join", "pair-wise synchronization", "optimistic replication", "formal specification", "SETS calculus", "grow-only set", "replicated counter"]
abstract: |
  Traditional replica control mechanisms such as quorum consensus, primary replicas and other strong consistency approaches are unable to provide a useful level of availability on unconstrained mobile environments. We define an environment thats exploits pair-wise communication and allows autonomous creation and joining of replicas while ensuring eventual convergence. A set of composable components (ADTs) are formally specified using the SETS Calculus. These components can be used to build simple distributed applications that take advantage of peer-to-peer communication between mobile hosts.
bibtex: |
  @techreport{scadt,
    author      = {Carlos Baquero and Francisco Moura},
    title       = {Specification of Convergent Abstract Data Types for Autonomous Mobile Computing},
    institution = {Departamento de Inform{\'a}tica, Universidade do Minho},
    month       = oct,
    year        = {1997}
  }
---

## Summary

Quorums, primary copies and other strong-consistency schemes give little availability when mobile devices are disconnected for long periods and meet each other only occasionally. This report gives up strong consistency for **permanent availability**: replicas can be created, copied and merged **autonomously**, using only **pair-wise communication**, and are guaranteed to **converge** once they have all merged. The question it answers is which data types allow this without aborting operations or losing updates.

- **Environment.** Each replica belongs to an abstract entity, has a type, an identifier and a storage. Replicas are passive data that any node can operate on, so replica identity is independent of node identity.
  - **Incorporation:** operations move a replica up a **partial order** of states that each type defines with a Leq operation.
  - **Fork** splits a replica into two equal replicas.
  - **Join** merges two replicas into the **least replica that incorporates both**, their least upper bound.
- **Semi-lattice requirement.** Since any two replicas can be joined, replica states form a **join semi-lattice**, so joins are **idempotent, commutative and associative**. Merges add no spurious information and their order does not matter. Each type can be checked against these laws; an appendix sketches the check for the grow-only set.
- **Composable components**, specified in the SETS calculus (set-theoretic, with Type, Interface, State and Model sections and inheritance):
  - **Basic** and **Const**: state written once, before replication; useful for constant headers.
  - **IncSet**: a grow-only set, joined by union.
  - **IncDecSet**: insert and erase kept as two sets of inserted and erased elements, intended for mailbox-like data.
  - **ConstSeq**: fixed sequences of components, joined component-wise (products of semi-lattices are semi-lattices), for building compound structures.
  - **IncMap**: a grow-only map whose values are components joined recursively on matching keys.
  - **IncNat**: a counter. Increments are not idempotent, so each replica records increments under identifiers that **Fork splits** in two, and rejoins don't count them twice.
- **Applications.** Personal information management on handheld devices (phone books, organizers) and merging data spread by user mobility (bookmarks, mailboxes, newsrc files). A Java implementation of the components was used to build a Netscape bookmarks reconciler that composes six component types.
- **Related work.** Ficus and Rumor (Rumor's version vectors limit the number of replicas), Bayou (per-operation merges into a tentative log, with a primary for committing) and the authors' GIM system. Unbounded autonomous replica creation calls for a generalization of version vectors.

## Cite this paper for

- **An early (1997) formulation of state-based convergent replicated data types:** merge defined as the least upper bound of a partial order on states, giving a join semi-lattice whose idempotent, commutative and associative join ensures eventual convergence. These are the ideas later formalized as state-based CRDTs.
- **Formally specified, composable convergent components:** grow-only set, add/erase set, products (sequences), grow-only maps with recursively merged values, and a counter with fork-generated identifiers.
- **Autonomous replica fork and join under pair-wise synchronization** in unconstrained mobile settings.

## Related papers (Carlos Baquero and co-authors)

- [A Human Centered Perspective for Mobile Information Sharing and Delivery]({{ '/papers/human-centered-mobile-information-sharing/' | relative_url }}). ECOOP '96 Workshop on Mobility and Replication, with António Sousa, José Orlando Pereira, Rui Oliveira and Francisco Moura, on the GIM system: replicated objects spread epidemically among mobile hosts, with concurrent revisions merged by the application.
- [Using Structural Characteristics for Autonomous Operation]({{ '/papers/structural-characteristics-autonomous-operation/' | relative_url }}). ACM SIGOPS Operating Systems Review 1999, the published follow-up on convergent components for replicas shared by autonomous mobile devices.
- [Causality in Autonomous Mobile Systems]({{ '/papers/causality-autonomous-mobile-systems/' | relative_url }}). ERSADS 1999, on tracking causality among replicas that are freely created, duplicated and merged, as this report's related work calls for.
- [Indirect Calls: Remote Invocations on Loosely Coupled Systems]({{ '/papers/indirect-calls-loosely-coupled-systems/' | relative_url }}). Technical report 1996, earlier work on communication between intermittently connected machines.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011, the later formalization of state-based and operation-based CRDTs.
- [Composition in State-based Replicated Data Types]({{ '/papers/composition-state-based-replicated-data-types/' | relative_url }}). Bulletin of the EATCS 2017, on building CRDTs by composing lattices, including products and maps.
