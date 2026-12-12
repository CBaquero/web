---
layout: paper
title: "Towards Efficient Time-stamping for Autonomous Versioning"
description: "Short paper at EPCM'99 (Portuguese Meeting on Mobile Computing, Tomar) sketching a decentralized versioning scheme. It detects concurrent updates among any number of replicas, created and merged autonomously, without the global replica identifiers that vector timestamps need. It compares only versions that coexist, not all past events, and so needs less space than full autonomous-causality time-stamping. The current versions are viewed as a partition of a universe, each identified by a boolean expression written as a string of 0s and 1s. Forking a version adds a variable, splitting it in two; merging sums two expressions, which can then be simplified as with Karnaugh maps, so past branching collapses once branches reconverge. Each stamp has two parts: the version's identity, and the nearest ancestor that was modified. Comparing the second parts is enough to decide whether one version dominates another or the two are concurrent. A forerunner of version stamps."
authors: ["Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "EPCM'99, Encontro Português de Computação Móvel (Portuguese Meeting on Mobile Computing), Tomar, Portugal, informal proceedings"
venue_type: conference
year: 1999
pub_date: "1999/11"
pdf: /pdf/baquero1999-time-stamping-autonomous-versioning-epcm-authorversion.pdf
pdf_version: "Authors' version (November 1999), with a notice of the meeting. Overbars marking negated variables are lost in extracted text but appear on the page."
other_versions:
  - label: "Copy in RepositóriUM (University of Minho), hdl 1822/38253"
    url: "https://hdl.handle.net/1822/38253"
keywords: ["causality tracking", "version vectors", "vector timestamps", "autonomous causality", "decentralized versioning", "optimistic replication", "mobile computing", "concurrency detection", "fork and join", "boolean expressions", "Karnaugh maps", "version stamps"]
abstract: |
  We sketch a decentralized versioning scheme that handles the detection of concurrent updates among an arbitrary number of replicas, overcoming the limitations that a centralized knowledge of that number imposes to Mobile Computing.
bibtex: |
  @inproceedings{BA99,
    author    = {Carlos Baquero and Paulo S{\'e}rgio Almeida},
    title     = {Towards Efficient Time-stamping for Autonomous Versioning},
    booktitle = {Actas informais do EPCM'99, Encontro Portugu{\^e}s de Computa{\c c}{\~a}o M{\'o}vel},
    address   = {Tomar, Portugal},
    month     = nov,
    year      = {1999}
  }
---

## Summary

Vector timestamps, which first appeared in a versioning scheme (Parker et al.'s version vectors), assume a globally known set of replicas. In mobile computing, nodes cooperate in arbitrary groups and replicas are created and merged **autonomously**, so that assumption fails. The authors' earlier work defined *autonomous causality* and a time-stamping scheme that captures it among all events. This short paper sketches a **cheaper scheme for versioning**. It doesn't order every past event; it only compares **versions that coexist**, which is all a versioning system needs.

- **Versions as a partition.** At any moment, the existing versions partition a universe.
  - Each version is identified by a **boolean expression**, written as a string over {0, 1}: a digit's position names a variable, and its value says whether the variable is plain or negated.
  - The expressions of all current versions sum to true.
  - **Forking** a version refines it with one more variable, splitting it in two.
  - **Merging** two versions sums their expressions, which can then be **simplified** with standard techniques such as **Karnaugh maps**. Branching collapses once branches reconverge, even partially.
- **Two-part stamps.** Each stamp has two parts:
  - the version's **identity**, the part of the universe it represents;
  - the **nearest ancestor that was modified**, since forks and merges without updates don't count as changes.

  **Comparing the second parts** decides whether one version **dominates** another or whether they are **concurrent**.
- **Examples.**
  - If one of two branches was never modified, its merge with the other needs no conflict resolution.
  - If one replica forks into several, only one of which is updated, then when all reconverge the updated branch dominates automatically, and the whole history simplifies to a single update step.
- **Application.** A versioning tool for **copying files** among fixed and mobile machines and removable media. It tells users when a copy can safely replace another, and when the two evolved concurrently and must be reconciled first. A formal treatment was left for future work.

## Cite this paper for

- **An early decentralized versioning mechanism** that detects concurrent updates among an unbounded number of autonomously created replicas, without global replica identifiers.
- **Fork and join of version identifiers as refinement and sum of boolean expressions**, with simplification on convergence: a precursor of version stamps and interval tree clocks.
- **Comparing only coexisting versions** rather than all events, to save space relative to full causality tracking.

## Related papers (Carlos Baquero and co-authors)

- [Causality in Autonomous Mobile Systems]({{ '/papers/causality-autonomous-mobile-systems/' | relative_url }}). ERSADS 1999, which introduced autonomous causality and the fuller time-stamping scheme that this paper makes more efficient for versioning.
- [Version Stamps — Decentralized Version Vectors]({{ '/papers/version-stamps/' | relative_url }}). ICDCS 2002, the formalized decentralized versioning mechanism that grew out of this sketch.
- [MobiSnap: Managing Database Snapshots in a Mobile Environment]({{ '/papers/mobisnap-database-snapshots-mobile/' | relative_url }}). The other paper at EPCM'99 with Carlos Baquero as author.
- [Panasync: Dependency Tracking among File Copies]({{ '/papers/panasync-dependency-tracking-file-copies/' | relative_url }}). ACM SIGOPS European Workshop 2000, the file-copying application anticipated here.
- [Interval Tree Clocks]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008, a later fork-event-join causality mechanism for dynamic sets of replicas.
