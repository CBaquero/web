---
layout: paper
title: "Mobile Transaction Management in Mobisnap"
description: "Mobisnap lets disconnected mobile clients of a relational database submit mobile transactions: PL/SQL-based programs with preconditions and alternatives that are re-executed at the central server, with user notification of the final outcome. Leased reservations (escrow, slot, value-change, value-use) let a client guarantee a transaction's result while disconnected."
authors: ["Nuno Preguiça", "Carlos Baquero", "J. Legatheaux Martins", "Francisco Moura", "Henrique Domingos", "Rui Oliveira", "J. Orlando Pereira", "Sérgio Duarte"]
venue: "Current Issues in Databases and Information Systems (ADBIS-DASFAA 2000)"
venue_type: conference
series: "LNCS 1884"
firstpage: 379
lastpage: 386
year: 2000
pub_date: "2000/09"
publisher: "Springer"
doi: "10.1007/3-540-44472-6_33"
pdf: /pdf/preguica2000-mobisnap-adbis-authorversion.pdf
pdf_version: "Authors' version (31 May 2000; the copy formerly on Carlos Baquero's university homepage), with the Springer notice. Its 8 pages match the published page range. Author order follows this copy's byline; Springer's metadata lists the authors in a different order."
keywords: ["mobile databases", "mobile transactions", "disconnected operation", "optimistic replication", "reservations", "escrow", "leases", "PL/SQL", "awareness", "semantic conflict resolution"]
abstract: |
  In this paper we describe a transaction management system designed to face the inherent characteristics of mobile environments. Mobile clients cache subsets of the database state and allow disconnected users to perform transactions independently. Transactions are specified as mobile transactional programs that are propagated and executed in the server, thus allowing the validation of transactions based on application-specific semantics. In the proposed model (as in others previously presented in literature) the final result of a transaction is only determined when the transaction is processed in the central server. Users may be notified of the results of their transactions using system support (even when they are no longer using the same application or even the same computer). Additionally, the system implements a reservation mechanism in order to guarantee the results of transactions performed in disconnected computers.
bibtex: |
  @inproceedings{PreguicaBMMDOPD00,
    author    = {Nuno Pregui{\c{c}}a and Carlos Baquero and J. Legatheaux Martins and Francisco Moura and Henrique Domingos and Rui Oliveira and J. Orlando Pereira and S{\'{e}}rgio Duarte},
    title     = {Mobile Transaction Management in {Mobisnap}},
    booktitle = {Current Issues in Databases and Information Systems, {ADBIS-DASFAA} 2000},
    series    = {Lecture Notes in Computer Science},
    volume    = {1884},
    pages     = {379--386},
    publisher = {Springer},
    year      = {2000},
    doi       = {10.1007/3-540-44472-6_33}
  }
---

## Summary

**Mobisnap** is a relational database system for mobile environments. A mostly connected **central server** holds the primary copy, and clients cache subsets of the database so they can keep working while **disconnected**. The paper presents its transaction model, built on three principles and illustrated with a salesforce application (orders, stock and demo scheduling).

- **Mobile transactions are programs.** Updates are submitted as **mobile transactions** written in an extended subset of **PL/SQL**, stating preconditions, postconditions and **alternatives** (for example, try two possible demo slots). The final result is determined by **re-executing the program at the server**. Conflicts are thus resolved with application semantics rather than read/write conflict detection, and only short locks are needed.
- **Awareness is a first-class feature.** Users are usually offline when the final outcome is known, so transactions can **notify** users by e-mail, SMS or pager, and the server keeps a log of all results.
- **Guarantees through reservations.** Combining **escrow** techniques with **leases**, clients can obtain time-limited reservations of four kinds:
  - **escrow**, a share of a divisible quantity such as stock;
  - **slot**, the right to insert a given record, such as a meeting slot;
  - **value-change**, the right to modify given values;
  - **value-use**, the right to use a value such as a price, even if it is updated.
- **Local outcomes.** Run on the client, a transaction ends in one of four states:
  - **reservation commit**: guaranteed to commit if it reaches the server before its leases expire;
  - **tentative commit**;
  - **tentative abort**;
  - **unknown**, when the cached data is insufficient.
- **System model.** Clients keep a committed and a tentative copy of the replicated data. Each database's **reservation script** defines what can be reserved, by whom and for how long.

The related-work section compares Mobisnap with Oracle Lite, Bayou, Gray et al.'s two-tier replication and multiversion reconciliation. Unlike those systems, Mobisnap can **guarantee** results on the mobile device.

## Cite this paper for

- **Mobile transactions as server-re-executed programs** (PL/SQL with preconditions and alternatives) for semantic conflict resolution in mobile databases.
- **Leased reservations** (escrow, slot, value-change, value-use) that let disconnected clients guarantee transaction outcomes.
- **Awareness/notification support** for transactions whose outcome is decided after the user disconnects.

## Related papers (Carlos Baquero and co-authors)

- [MobiSnap: Managing Database Snapshots in a Mobile Environment]({{ '/papers/mobisnap-database-snapshots-mobile/' | relative_url }}). EPCM'99, the earlier short paper that set out the MobiSnap design.
- [Forby: Providing Groupware Features Relying on Distributed File System Event Dissemination]({{ '/papers/forby-groupware-file-system-events/' | relative_url }}). CRIWG 2009, a later collaboration with Nuno Preguiça.
- [SwiftCloud: Fault-Tolerant Geo-Replication Integrated all the Way to the Client Machine]({{ '/papers/swiftcloud-geo-replication-client-machine/' | relative_url }}). SRDS Workshops 2014.
- [Exactly-Once Quantity Transfer]({{ '/papers/exactly-once-quantity-transfer/' | relative_url }}). SRDS Workshops 2015.
- [Using Structural Characteristics for Autonomous Operation]({{ '/papers/structural-characteristics-autonomous-operation/' | relative_url }}). ACM OSR 1999.
