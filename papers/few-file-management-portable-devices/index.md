---
layout: paper
title: "FEW: File Management for Portable Devices"
description: "Early design of FEW (Files EveryWhere), a replicated file system that treats portable storage devices (flash drives, media players, phones) as first-class replica holders, presented at IWSSPS 2005. Files are grouped in containers, created automatically when users copy files between storage units and extended from access traces and rules. Any replica can be read or written. Invalidation reports are sent best-effort, and replicas synchronize in pairwise epidemic sessions prioritized by file ranking. Update logs are inferred on file close by type-specific diffing (line-based text, XML, or set-state for unknown types). Concurrent updates are merged with operational transformation, keeping multiple versions on conflict, and a golden replica per file holds the full log for garbage collection. Autonomous replica creation calls for version tracking without global identifiers, such as version stamps. Built as a FiST stackable file system."
authors: ["Nuno Preguiça", "Carlos Baquero", "J. Legatheaux Martins", "Marc Shapiro", "Paulo Sérgio Almeida", "Henrique Domingos", "Victor Fonte", "Sérgio Duarte"]
venue: "International Workshop on Software Support for Portable Storage (IWSSPS 2005), San Francisco, CA, March 2005"
venue_type: conference
year: 2005
pub_date: "2005/03"
pdf: /pdf/preguica2005-few-file-management-portable-devices-iwssps-authorversion.pdf
pdf_version: "Authors' final version (February 2005), with a notice of the workshop. Same text as the HAL copy."
other_versions:
  - label: "HAL: inria-00444798"
    url: "https://inria.hal.science/inria-00444798"
keywords: ["portable storage", "mobile computing", "distributed file systems", "optimistic replication", "read-any-write-any", "epidemic synchronization", "operational transformation", "conflict resolution", "update log inference", "file containers", "version tracking", "stackable file system", "FiST"]
abstract: |
  In recent years, an increasing number of portable devices with large amounts of storage have become widely used. In this paper, we present the early design of the FEW system, a system that aims to ease file management in the new mobile environment. To this end, the system will manage file replicas stored in fixed and portable storage devices. It will provide an automatic mechanism to establish new file replicas by analyzing file system activity. The system will automatically and incrementally synchronize all file replicas exploring the available network connectivity and the availability of portable storage devices. To merge concurrent updates, operational transformation techniques will be used.
bibtex: |
  @inproceedings{preguica:inria-00444798,
    author    = {Pregui{\c c}a, Nuno and Baquero, Carlos and Legatheaux Martins, Jos{\'e} and Shapiro, Marc and Almeida, Paulo S{\'e}rgio and Domingos, Henrique and Fonte, Victor and Duarte, S{\'e}rgio},
    title     = {{FEW}: File Management for Portable Devices},
    booktitle = {International Workshop on Software Support for Portable Storage},
    address   = {San Francisco, CA, United States},
    month     = mar,
    year      = {2005},
    url       = {https://inria.hal.science/inria-00444798}
  }
---

## Summary

By 2005, users carried gigabytes on flash drives, phones and media players with disk-like reliability. Older mobile data systems such as Coda and Bayou weren't designed for them, and newer ones used portable storage only as a cache (Coda lookaside caching, BlueFS), or served a single user (PersonalRAID, Footloose) or assumed constant connectivity (Segank). **FEW (Files EveryWhere)** is an early design for a **multi-user** replicated file system in which portable devices are **first-class replica holders**, synchronized **peer to peer**.

- **File containers.** The unit of replication is a container: a set of files with a system-wide identity, which can be partially replicated and placed under different base directories on each device.
  - **Copying files** between storage units automatically creates a container or a new container replica. Deleting all of a replica's files retires it.
  - Related files are added by rules (for example, the .h files next to a .cc file) and from **access traces**, an idea akin to Coda and SEER hoarding.
  - **Temporary replicas** of recently used containers are created automatically.
  - Replicas are located through an overlay multicast group per container (such as Scribe).
- **Access and synchronization.**
  - **Read-any-write-any:** each write changes one replica, and **invalidation reports** go out best-effort.
  - Replicas converge through **pairwise epidemic sessions**, triggered by invalidations and run periodically. Logs are ordered by relevance and **file ranking**, so synchronization proceeds **incrementally** as connectivity allows.
  - Reads may pick a replica for freshness, performance or energy.
  - FEW is built as a stackable file system with **FiST**. It is meant to detect files modified outside its control by storing digests.
- **Version tracking.** Replicas can be created just from the replicated entity's identity, which rules out version vectors with global replica identifiers. Autonomous techniques such as **version stamps** are needed instead, and detected retirements reduce tracking load.
- **Inferred operation logs.** When a file is **closed**, a type-specific tool **diffs** the old and new states to infer operations:
  - line operations for text files;
  - XML diffs for XML files;
  - a *set state* operation for unknown types.

  Users can register tools for other types, and the logs are compressed.
- **Reconciliation by operational transformation (OT).**
  - Received operations are transformed against concurrent ones, so replicas converge while synchronizing peer to peer. For example, a concurrent line insert shifts position.
  - On conflict: multiple line versions in RCS/CVS style for text, multiple element versions for XML, and for opaque files either multiple versions or a single winner.
  - A **golden replica** per file keeps the complete log, which makes log garbage collection simple.

## Cite this paper for

- **Portable storage devices as first-class, peer-to-peer replicas** in a multi-user file system, with automatic container creation from file copies and access traces.
- **Inferring semantic update logs by diffing on file close**, combined with **operational transformation** to reconcile concurrent file updates.
- **The need for autonomous version tracking** (no global replica identifiers) when replicas are created freely.

## Related papers (Carlos Baquero and co-authors)

- [Version Stamps — Decentralized Version Vectors]({{ '/papers/version-stamps/' | relative_url }}). ICDCS 2002, the autonomous version-tracking technique this design cites for replica identity without global identifiers.
- [Interval Tree Clocks]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008, a later, more compact mechanism for causality tracking with autonomously created replicas.
- [Panasync: Dependency Tracking among File Copies]({{ '/papers/panasync-dependency-tracking-file-copies/' | relative_url }}). ACM SIGOPS European Workshop 2000, on tracking causality among file copies, including copies on removable media.
- [Mobile Transaction Management in Mobisnap]({{ '/papers/mobile-transaction-management-mobisnap/' | relative_url }}). ADBIS-DASFAA 2000, earlier joint work by many of the same authors on disconnected mobile data access.
