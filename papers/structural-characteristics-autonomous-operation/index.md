---
layout: paper
title: "Using Structural Characteristics for Autonomous Operation"
description: "Proposes convergent components for replicated data shared by autonomous mobile devices: grow-only sets, add/delete pairs of grow-only sets, and sequence and labeled-map compositions, whose pairwise merge must be idempotent, commutative and associative so that any replicas can fork and join freely. Includes a Java toolkit with mergers for mail folders and Netscape bookmark files; an early precursor of state-based CRDTs."
authors: ["Carlos Baquero", "Francisco Moura"]
venue: "ACM SIGOPS Operating Systems Review"
venue_type: journal
volume: 33
issue: 4
firstpage: 90
lastpage: 96
year: 1999
pub_date: "1999/10"
publisher: "ACM"
doi: "10.1145/334598.334614"
pdf: /pdf/baquero1999-structural-characteristics-osr-authorversion.pdf
pdf_version: "Authors' version (the copy formerly on Carlos Baquero's university homepage, regenerated from its PostScript at A4 size), with the ACM notice. Its text matches the published paper."
keywords: ["mobile computing", "replication", "conflict resolution", "autonomous operation", "convergent data types", "merge", "grow-only set", "pairwise reconciliation", "idempotent commutative associative merge", "CRDT precursor"]
abstract_heading: "Overview (the paper has no abstract; written for this page)"
abstract: |
  Mobile devices can communicate directly, yet applications rarely support mobile-to-mobile cooperation. This paper calls the pattern autonomous operation: replicas are created and merged pairwise, whenever devices happen to meet, with no primary copy. It observes that many legacy data formats (sent-mail folders, .newsrc files, high-score tables, bookmark files) are already structurally convergent. It proposes a hierarchy of convergent components, with merges required to be idempotent, commutative and associative, and a Java toolkit for building file mergers from them.
bibtex: |
  @article{BaqueroM99,
    author    = {Carlos Baquero and Francisco Moura},
    title     = {Using Structural Characteristics for Autonomous Operation},
    journal   = {{ACM} SIGOPS Operating Systems Review},
    volume    = {33},
    number    = {4},
    pages     = {90--96},
    year      = {1999},
    doi       = {10.1145/334598.334614}
  }
---

## Summary

Mobile devices could synchronize **directly with each other**, but applications usually support only synchronization with a central host. The paper calls this missing pattern **autonomous operation**: replicas are created and merged **pairwise**, whenever devices meet, with all replicas equal and no primary copy. Supporting it needs data types whose merges always converge.

- **Structurally convergent data already exists.**
  - A sent-mail folder replicated on two machines is a **grow-only set**, merged by union.
  - .newsrc files hold sets of ranges of read articles.
  - A top-k high-score table can be merged by an ordered merge that keeps the k best.
  - Bookmark files are nested sets of folders and URLs.
- **Convergent components.**
  - **Basic components:** constants, grow-only sets with union as merge, delete-only sets, and add/delete sets modelled as a **pair of grow-only sets** (inserted and deleted elements).
  - **Composition:** a fixed **sequence** of components merged element-wise, and a **labelled** composition, a map from labels to components that merges components with equal labels.
  - Each component specifies Init, Fork, Join and **Leq**, the order in which its state evolves. For example, INCSET is a grow-only set.
- **Environment model.** Every operation is always available, with no locks. Any replica can fork a new one, and any two replicas can be merged. Merge must be **idempotent, commutative and associative**, so every order of pairwise reconciliation gives the same result.
- **Toolkit.** The components are implemented as a hierarchy of **Java classes**, with an intermediate language for reading legacy files into component structures and writing them back. Examples include mergers for **pine mail folders** (a map from folder names to grow-only sets of messages) and **Netscape bookmark files**.

These are join-based merges, with an explicit evolution order, idempotence, commutativity and associativity, and composition through maps. They anticipate ideas later formalized in state-based [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}).

## Cite this paper for

- An early (1999) framework of **convergent replicated data components** with **idempotent, commutative and associative merge**, a precursor of state-based CRDTs.
- **Autonomous operation**: symmetric, pairwise fork/join replication among mobile devices, with no primary replica.
- **Grow-only and add/delete (two-set) components** and **map/sequence composition**, applied to mergers for legacy files such as mail folders, .newsrc files and bookmarks.

## Related papers (Carlos Baquero and co-authors)

- [MobiSnap: Managing Database Snapshots in a Mobile Environment]({{ '/papers/mobisnap-database-snapshots-mobile/' | relative_url }}). EPCM'99, the same group's design for SQL database access from disconnected mobile clients.
- [Specification of Convergent Abstract Data Types for Autonomous Mobile Computing]({{ '/papers/convergent-abstract-data-types-mobile-computing/' | relative_url }}). Technical report 1997, with Francisco Moura, an early formulation of convergent data types whose replicas form a join semi-lattice under autonomous fork and join.
- [Causality in Autonomous Mobile Systems]({{ '/papers/causality-autonomous-mobile-systems/' | relative_url }}). ERSADS 1999, an early time-stamping scheme for causality with fork (duplication) and join (combination) and no global identities.
- [Improving Causality Logging in Mobile Computing Networks]({{ '/papers/improving-causality-logging-mobile-networks/' | relative_url }}). ACM MC2R 1998.
- [Version Stamps — Decentralized Version Vectors]({{ '/papers/version-stamps/' | relative_url }}). ICDCS 2002, causality tracking for the same fork/join model.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011.
- [Composition in State-based Replicated Data Types]({{ '/papers/composition-state-based-replicated-data-types/' | relative_url }}). Bulletin of the EATCS, 2017.
