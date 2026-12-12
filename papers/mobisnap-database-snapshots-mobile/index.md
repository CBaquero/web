---
layout: paper
title: "MobiSnap: Managing Database Snapshots in a Mobile Environment"
description: "Short paper at EPCM'99 (Portuguese Meeting on Mobile Computing, Tomar) introducing the MobiSnap project. MobiSnap is middleware for SQL applications on mobile computers that keep working against a central relational database at every level of connectivity, including none. Clients cache database snapshots, made of table snapshots that select rows and columns by condition. Transactions written in an extended PL/SQL subset carry preconditions and integrity conditions, are logged on the client and reintegrated at the server later, and notify users of their real outcome. A server-side proxy per client tracks how far the cached data has diverged, and warns the user, possibly through SMS, when a threshold is crossed; metrics of data importance decide notification urgency and when to propagate updates. The design paper behind Mobile Transaction Management in Mobisnap (2000)."
authors: ["Nuno Preguiça", "Carlos Baquero", "José Legatheaux Martins", "Francisco Moura", "Henrique João", "Rui Oliveira", "José Orlando Pereira"]
venue: "EPCM'99, Encontro Português de Computação Móvel (Portuguese Meeting on Mobile Computing), Tomar, Portugal, informal proceedings"
venue_type: conference
year: 1999
pub_date: "1999/11"
pdf: /pdf/preguica1999-mobisnap-database-snapshots-epcm-authorversion.pdf
pdf_version: "Authors' version (November 1999), with a notice of the meeting."
other_versions:
  - label: "Copy in RepositóriUM (University of Minho), hdl 1822/38929"
    url: "https://hdl.handle.net/1822/38929"
keywords: ["mobile computing", "mobile databases", "disconnected operation", "database snapshots", "SQL", "PL/SQL", "mobile transactions", "data divergence", "weak consistency", "caching", "legacy applications", "MobiSnap"]
abstract: |
  This paper presents MobiSnap, a research project that aims to support the development of SQL based applications for mobile environments, providing configurable support for data divergence control and connectivity abstractions. One of the project goals is to assist the migration of legacy SQL based applications into these new operational platforms.
bibtex: |
  @inproceedings{Preguica99MobiSnap,
    author    = {Nuno Pregui{\c c}a and Carlos Baquero and Jos{\'e} Legatheaux Martins and Francisco Moura and Henrique Jo{\~a}o and Rui Oliveira and Jos{\'e} Orlando Pereira},
    title     = {{MobiSnap}: Managing Database Snapshots in a Mobile Environment},
    booktitle = {Actas informais do EPCM'99, Encontro Portugu{\^e}s de Computa{\c c}{\~a}o M{\'o}vel},
    address   = {Tomar, Portugal},
    month     = nov,
    year      = {1999}
  }
---

## Summary

Most information servers are relational databases reached through SQL, but in 1999 there was no common framework for writing mobile applications that use them under reduced, varying or absent connectivity. This short paper presents the **MobiSnap** project, which set out to build that framework as **middleware between mobile clients and a central SQL database**. Its aims are clear semantics in every connectivity scenario and an easy path for **migrating legacy SQL applications**. The running examples are travelling sellers who check products and enter orders, and phone users who manage a stock portfolio.

- **Database snapshots.** Caching and update propagation are built on snapshots.
  - A database snapshot is made of **table snapshots**, each a subset of a table's rows and columns, selected by a condition.
  - Prefetching would combine **user profiles** with data clustering.
- **Transactions with preconditions.** Strict consistency is rarely needed, so users keep working on cached data while disconnected.
  - Transactions, written in an **extended subset of PL/SQL**, state **preconditions and integrity conditions** that decide whether they are still valid when they reach the server.
  - They are **logged** on the client and later **reintegrated** at the central database, and may or may not be applied to the local cache first.
  - Transactions can also touch data that isn't cached, so the client works under any connectivity.
  - Users get **awareness information** on each transaction's real outcome.
- **Divergence control.** Near the server, a **proxy for each mobile client** tracks changes to the data that client caches.
  - When divergence crosses a **user-defined threshold**, the user is told to synchronize, or at least warned.
  - Synchronous sessions combine with **asynchronous notifications such as GSM SMS**, which still reach users where a connection can't be set up.
- **Data importance.** The value of consistency differs between items and even between value ranges: sellers need exact prices, but exact stock only when supplies run short. Metrics of **data importance** would decide how urgently to notify users and when clients should **propagate updates** to raise the chance that transactions succeed.

## Cite this paper for

- **The original design statement of MobiSnap**: SQL middleware for mobile clients with configurable divergence control and connectivity abstractions.
- **Snapshot-based caching of relational data** on mobile computers, with table snapshots defined by row and column conditions.
- **Mobile transactions with preconditions**, logged on the client and reintegrated at the server, with user awareness of their outcome.
- **Server-side divergence tracking per client**, with threshold-based notification over asynchronous channels such as SMS.

## Related papers (Carlos Baquero and co-authors)

- [Mobile Transaction Management in Mobisnap]({{ '/papers/mobile-transaction-management-mobisnap/' | relative_url }}). ADBIS-DASFAA 2000, the follow-up paper on the mobile transaction model this design proposed.
- [Using Structural Characteristics for Autonomous Operation]({{ '/papers/structural-characteristics-autonomous-operation/' | relative_url }}). ACM OSR 1999, the same group's work on operating on replicated data while disconnected.
- [Towards Efficient Time-stamping for Autonomous Versioning]({{ '/papers/time-stamping-autonomous-versioning/' | relative_url }}). The other paper at EPCM'99 with Carlos Baquero as author.
- [FEW: File Management for Portable Devices]({{ '/papers/few-file-management-portable-devices/' | relative_url }}). IWSSPS 2005, a later mobile data-management collaboration with Nuno Preguiça.
