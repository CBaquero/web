---
layout: paper
title: "A Human Centered Perspective for Mobile Information Sharing and Delivery"
description: "ECOOP '96 workshop paper (II Workshop on Mobility and Replication, Linz, July 1996) on a communication layer for groups of mostly disconnected mobile hosts running personal information management applications, with meeting scheduling as the case study. Taking lessons from how people coordinate without being connected at the same time, the design replaces messages with replicated objects. Objects live in deposits, one per possible network partition. Clients read and write local copies and return new revisions. Deposits exchange revisions epidemically, by any transport, and when they find concurrent revisions ask a client to merge them into one that supersedes both. A Unix prototype (AMIGOS project; the authors' later reports call it the GIM replication system) has passive repositories, routing, garbage collection and pluggable transport agents (NFS, FTP, UUCP, e-mail, Usenet News, even floppy disks), with a C++ API."
authors: ["António Sousa", "Carlos Baquero", "José Orlando Pereira", "Rui Oliveira", "Francisco Moura"]
venue: "ECOOP '96 II Workshop on Mobility and Replication (Linz, Austria, July 1996); in M. Mühlhäuser (ed.), Special Issues in Object-Oriented Programming: Workshop Reader of ECOOP '96, dpunkt.verlag, 1997"
venue_type: conference
year: 1996
pub_date: "1996/07"
publisher: "dpunkt.verlag"
pdf: /pdf/sousa1996-human-centered-mobile-information-sharing-wmr-authorversion.pdf
pdf_version: "Authors' version (May 1996), re-distilled from the original PostScript so the text is searchable (the fi and fl ligatures drop out of extracted text), with a notice of the workshop and the published reader."
other_versions:
  - label: "Copy in RepositóriUM (University of Minho), hdl 1822/38818"
    url: "https://hdl.handle.net/1822/38818"
keywords: ["mobile computing", "disconnected operation", "semi-connected operation", "personal information management", "optimistic replication", "weak consistency", "epidemic dissemination", "concurrent revisions", "application-level merge", "meeting scheduling", "store-and-forward", "GIM", "AMIGOS project"]
abstract_heading: "Overview (the paper has no abstract; written for this page)"
abstract: |
  The paper designs a communication layer for groups of mobile hosts that are usually disconnected, aimed at personal information management, with meeting scheduling as the case study. Observing how people schedule meetings without being reachable at the same time (spreading the word, merging partial agreements when they meet, acting on incomplete local views), it replaces message passing with replicated objects: clients read and write local copies held by deposits, deposits exchange revisions whenever they can reach each other, and concurrent revisions are merged by an application client. A Unix prototype with pluggable transport agents is described.
bibtex: |
  @inproceedings{GIM,
    author    = {Ant{\'o}nio Sousa and Carlos Baquero and Jos{\'e} Orlando Pereira and Rui Oliveira and Francisco Moura},
    title     = {A Human Centered Perspective for Mobile Information Sharing and Delivery},
    booktitle = {Special Issues in Object-Oriented Programming: Workshop Reader of the 10th European Conference on Object-Oriented Programming ({ECOOP}'96), II Workshop on Mobility and Replication},
    editor    = {Max M{\"u}hlh{\"a}user},
    publisher = {dpunkt.verlag},
    address   = {Heidelberg},
    year      = {1997}
  }
---

## Summary

Mobile hosts spend most of their time disconnected, so the network is partitioned often and for long periods, and two hosts that need to exchange data are rarely in the same partition. Bandwidth, when there is some, can be scarce and expensive (semi-connected operation). This paper designs a communication layer for groups of such hosts, aimed at **personal information management**, with **meeting scheduling** as the case study.

- **Lessons from human coordination.** People schedule meetings without everyone being reachable at once:
  - they contact whoever they can directly;
  - they leave information where the target is likely to pass, or where anyone can pick it up;
  - they ask others to **spread the word** and **merge partial agreements** when they meet;
  - they **act on incomplete local views**.

  So information should spread through third parties, in no fixed order, and partial views must be mergeable. People also want an up-to-date shared state to read and change, not message handling.
- **Shared objects instead of messages.** Information is split into **replicated objects** held in **deposits**, one in every possible network partition.
  - Clients take a copy of an object's local representative, change it, and return it as a **new revision**.
  - Deposits that meet copy each other's missing revisions, epidemically. Usenet News is the model.
  - A deposit discards superseded revisions. When it finds **concurrent revisions**, neither derived from the other, it asks a client to perform an **application-specific merge** that supersedes both.
- **Prototype.** It ran on Unix, in the AMIGOS project; the authors' later reports call it the GIM replication system. Each deposit has:
  - passive repositories (directories, one file per revision) for incoming, outgoing and local revisions;
  - a client interface that notifies clients of new revisions and of merges needed;
  - a routing subsystem driven by tables and revision headers;
  - a garbage collector for obsolete revisions and loop avoidance;
  - **transport agents** that can be anything that moves files: NFS, FTP, UUCP, e-mail, Usenet News, or floppy disks.

  Programmers use a C++ API: a deposit proxy and a base class for replicated objects.
- **Position.** Centralized servers and reliable group communication would give consistency but be unavailable under frequent partitions. Weak consistency gives availability, and the platform is offered as a tool to study real applications' behaviour under inconsistency.

## Cite this paper for

- **Replicated objects with epidemic, transport-independent propagation** among mostly disconnected mobile hosts, with **application-level merging of concurrent revisions**.
- **Human communication patterns** (spreading the word, merging partial views) as a design guide for mobile information sharing.
- **The GIM prototype** (AMIGOS project; named GIM in the authors' later reports), an early system for shared appointment management among mobile users.

## Related papers (Carlos Baquero and co-authors)

- [Synergetic State Evolution under Mobile Computing]({{ '/papers/synergetic-state-evolution-mobile-computing/' | relative_url }}). Technical report 1995, the author's earlier proposal for peer-to-peer replica evolution among mobile hosts, with human-inspired dissemination and loose and strict commits.
- [MobiScape: WWW Browsing under Disconnected and Semi-Connected Operation]({{ '/papers/mobiscape-www-browsing-disconnected/' | relative_url }}). Portuguese National WWW Conference 1995, with Victor Fonte, Francisco Moura and Rui Oliveira, on proxy-based caching and hoarding of web documents for mobile hosts.
- [A Portable Lightweight Approach to NFS Replication]({{ '/papers/portable-lightweight-nfs-replication/' | relative_url }}). ROSE '94, with Raquel Menezes and Francisco Moura, earlier work on replicating NFS file servers for availability without kernel or protocol changes.
- [Indirect Calls: Remote Invocations on Loosely Coupled Systems]({{ '/papers/indirect-calls-loosely-coupled-systems/' | relative_url }}). Technical report 1996, one-way invocations carried between intermittently connected machines by the same kinds of transports. Its acknowledgments credit the GIM project.
- [Specification of Convergent Abstract Data Types for Autonomous Mobile Computing]({{ '/papers/convergent-abstract-data-types-mobile-computing/' | relative_url }}). Technical report 1997, which formalizes data types whose replicas merge automatically, and cites GIM's version-vector detection and application merges as related work.
- [Causality in Autonomous Mobile Systems]({{ '/papers/causality-autonomous-mobile-systems/' | relative_url }}). ERSADS 1999, on tracking causality among replicas created and merged freely.
