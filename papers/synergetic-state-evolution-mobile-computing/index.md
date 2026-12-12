---
layout: paper
title: "Synergetic State Evolution under Mobile Computing"
description: "Technical report (University of Minho, May 1995) outlining the MATE (Mobile Applications Transactional Environment) subproject of AMIGOS and the planned direction of the author's PhD. Instead of reconciling mobile hosts with central support stations, replicas evolve progressively through contacts between any hosts. Each persistent object has an owning storage manager, which tracks the replica holders, and ownership can migrate. Updates spread by a human-inspired dissemination rule: when A meets B and knows something B should know, A offers it. Transactions have two commit levels: loose commits are locally visible, logged and abortable; strict commits are enforced by the replica owners. They spread as a loose-commit wave through replica holders and come back as a strict-commit wave. Locks are treated as time-limited delegation of read, write or commit guarantees from owners. A three-user meeting-scheduler example illustrates the protocols."
authors: ["Carlos Baquero"]
venue: "Technical report, Departamento de Informática, Universidade do Minho"
venue_type: preprint
report_type: "Technical report"
year: 1995
pub_date: "1995/05"
publisher: "Universidade do Minho"
pdf: /pdf/baquero1995-synergetic-state-evolution-mobile-techreport.pdf
pdf_version: "Author's technical report (May 1995), re-distilled from the original PostScript so the text is searchable. Symbols typeset in math mode (SM, MH, SS and replica names) drop out of extracted text but appear on the page."
keywords: ["mobile computing", "disconnected operation", "replica reconciliation", "peer-to-peer replication", "data ownership", "epidemic dissemination", "mobile transactions", "two-level commit", "loose and strict commits", "lock delegation", "leases", "MATE project", "AMIGOS project"]
abstract: |
  The recent trend towards mobility and ubiquitous computing issued a new perspective over the traditional models of distributed computation. Observation of Human behavior, in particular the study of Human information interchange techniques and protocols presents a simple, yet fruitful, mean of gathering insight on the possible protocols for interaction among mobile hosts. This work will try to go one step further on the study of mobile interactions by leaving the usual semi-centralized approach to mobile computing. Instead of focusing on the reconciliation of mobile hosts with the networked support stations, we will study the possibility of progressive adjustments, both by a mobile host and a support station and between mobile hosts.
bibtex: |
  @techreport{Synergetic,
    author      = {Carlos Baquero},
    title       = {Synergetic State Evolution under Mobile Computing},
    institution = {Departamento de Inform{\'a}tica, Universidade do Minho},
    month       = may,
    year        = {1995}
  }
---

## Summary

Usual frameworks for mobile computing treat support stations as holders of the "official" data, and mobile hosts as temporary copy holders that must eventually reconcile with them. This position report for the **MATE** (Mobile Applications Transactional Environment) subproject of **AMIGOS** proposes to drop that semi-centralized view. Data would evolve through **progressive adjustments** between any pair of hosts, mobile or fixed, following the example of Ficus and Bayou and taking cues from **how people exchange information**.

- **Connection states.** Hosts can be connected, partially connected over slow, unreliable links, or disconnected. The report focuses on connected versus disconnected.
- **Ownership.**
  - Each persistent object has replicas, one held by the **storage manager that owns it**. Owners may be mobile; for instance, each user owns their own calendar.
  - Owners know who holds replicas, and **ownership can migrate**. Replica holders are notified progressively.
- **Synergetic dissemination.** The rule mimics human cooperation: *"If A meets B or A can contact B, and A knows or thinks that knows something that B should know then: A will ask B if he needs it and will eventually hand him that information."* Hosts that receive an update also learn which holders weren't reached yet, and pass it on. Ways to limit the resulting redundancy are discussed.
- **Two commit levels**, following Pitoura and Bhargava's terminology:
  - A **loose commit** can be made on any replica. It is visible to later local transactions, logged for re-execution and conflict detection, and may still abort.
  - A **strict commit** needs the replica owners, and is a "global" commit only among the replica holders involved.
  - A transaction spreads as a **wave of loose commits** through the replica holders. It returns as a **wave of strict commits**, or of aborts if a replica is outdated or conflicts.
  - Conflicts are detected with operation compatibility matrices or richer invalidation specifications.
  - A **meeting-scheduling example** with three users and their calendars walks through these steps.
- **Locks as delegation.** An owner can grant **time-limited** guarantees on its replicas:
  - *reads*: no changes for a period, allowing strict reads by isolated transactions;
  - *writes*: temporary write rights, a borrowed replica without ownership migration;
  - *commits*: no strict commits for a period, so competing loose commits can be reconciled fairly.
- **Plan.** A C++ framework for mobility and transactional properties, developed in the author's PhD under Francisco Moura. The GIM mobile scheduler is a possible testbed.

## Cite this paper for

- **Peer-to-peer, progressive replica evolution** among mobile hosts, as opposed to reconciliation with central support stations, with an epidemic "tell what the other should know" dissemination rule.
- **Two-level (loose and strict) commits** spreading as waves through replica holders, with owner-based strict commitment.
- **Time-limited lock delegation from data owners** (read, write and commit guarantees) for disconnected transactions.

## Related papers (Carlos Baquero and co-authors)

- [Indirect Calls: Remote Invocations on Loosely Coupled Systems]({{ '/papers/indirect-calls-loosely-coupled-systems/' | relative_url }}). Technical report 1996, which cites this report for epidemic communication among mobile hosts.
- [A Human Centered Perspective for Mobile Information Sharing and Delivery]({{ '/papers/human-centered-mobile-information-sharing/' | relative_url }}). ECOOP '96 workshop, on the GIM meeting-scheduling system mentioned here as a testbed, also built on lessons from human information exchange.
- [Specification of Convergent Abstract Data Types for Autonomous Mobile Computing]({{ '/papers/convergent-abstract-data-types-mobile-computing/' | relative_url }}). Technical report 1997, a later turn from transactions to data types whose replicas merge automatically after pair-wise contacts.
- [Mobile Transaction Management in Mobisnap]({{ '/papers/mobile-transaction-management-mobisnap/' | relative_url }}). ADBIS-DASFAA 2000, later work on transactions from disconnected mobile clients, with leased reservations.
