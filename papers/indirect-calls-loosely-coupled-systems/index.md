---
layout: paper
title: "Indirect Calls: Remote Invocations on Loosely Coupled Systems"
description: "Technical report (University of Minho, February 1996) on one-way remote invocations for applications that are rarely connected at the same time, such as mobile computers that move between home and office or meet each other off the fixed network. Built on Xerox PARC's ILU (Inter-Language Unification) system without modifying it, two daemons intercept ILU's TCP invocations. Intercept-Freeze turns outgoing asynchronous calls into persistent message files. Melt-Deliver later delivers incoming ones to the server stubs. In between, messages can travel by e-mail, RCP or FTP, by hand on floppy disks or flash cards, or epidemically through casual contacts. A WWW bookmark synchronizer is the test case. The report discusses why ordered delivery conflicts with uncontrolled carriers and opts for unordered delivery, likening the trade-off to TCP versus UDP."
authors: ["Carlos Baquero"]
venue: "Technical report, Distributed Systems Group, Departamento de Informática, Universidade do Minho"
venue_type: preprint
report_type: "Technical report"
year: 1996
pub_date: "1996/02/29"
publisher: "Universidade do Minho"
pdf: /pdf/baquero1996-indirect-calls-techreport.pdf
pdf_version: "Author's technical report (29 February 1996), re-distilled from the original PostScript so the text is searchable (the fi and fl ligatures drop out of extracted text)."
keywords: ["mobile computing", "disconnected operation", "loosely coupled systems", "remote invocation", "asynchronous calls", "one-way messages", "store-and-forward", "epidemic communication", "ILU", "Inter-Language Unification", "delay-tolerant communication", "message ordering"]
abstract: |
  Integration of Mobile computers into World-wide networks is traditionally managed by hosting them into the fixed network. We argue that this approach excludes some important forms of interaction. We present a communication mechanism, suitable for developing applications that take advantage of transient connections. These communications can be supported by several transport mechanisms, including Email and plain file copying between non networked computers.
bibtex: |
  @techreport{icalls,
    author      = {Carlos Baquero},
    title       = {Indirect Calls: Remote Invocations on Loosely Coupled Systems},
    institution = {Departamento de Inform{\'a}tica, Universidade do Minho},
    month       = feb,
    year        = {1996}
  }
---

## Summary

The usual way to integrate mobile computers into worldwide networks is to treat them as occasionally connected guests of a fixed network. This early report argues that the approach **misses important forms of interaction**:

- applications on machines with **no network support**;
- two applications that **seldom run at the same time**;
- **casual interconnections** among mobile and fixed hosts, driven by physical mobility, such as a laptop moving daily between office and home, or two disconnected laptops meeting.

It proposes **indirect calls**: one-way remote invocations, with potentially long delivery delays, that can ride on any transport, in an epidemic fashion.

- **Base system.** Xerox PARC's **ILU** (Inter-Language Unification), an RPC-like object system whose interface specification language supports **asynchronous** (one-way) methods. The mechanism is orthogonal to ILU and requires **no changes** to it.
- **Interception and delivery.**
  - **Intercept-Freeze**, on the client, rewrites ILU's bindings so that outgoing invocations are captured and stored as **persistent message files** in an outbox, named to identify their destination.
  - **Melt-Deliver**, on the server, watches an inbox and replays the raw marshalled data to the application's server stubs over TCP.
  - Messages for other machines are forwarded onward.
- **Transport.** Messages move from outbox to inbox by any means: a Perl router using **e-mail** (uuencoded files), **RCP or FTP**, or **by hand** on floppy disks or flash PC cards between unnetworked machines.
- **Test case.** A **WWW bookmark synchronizer** (HotDaemon and HotClient), with asynchronous AddURL and AskAddURL methods, in the spirit of other loosely coupled applications such as appointment-book managers and bibliographic-database synchronization.
- **Ordering.** With uncontrolled carriers, enforcing FIFO delivery could mean waiting forever, or flooding carriers with undelivered messages. The system therefore delivers **unordered** and suggests ordered delivery as an optional mode, a trade-off like TCP versus UDP. Some messages arrive in under a second, others take days but still serve their purpose.

## Cite this paper for

- **Early work on delay-tolerant, store-and-forward remote invocation** for mobile and intermittently connected hosts (1996), including transport by e-mail and removable media.
- **Transparent interception of an RPC system's one-way calls** (ILU) to make them persistent and transport-independent.
- **The ordering trade-off under uncontrolled, epidemic message carriers.**

## Related papers (Carlos Baquero and co-authors)

- [Synergetic State Evolution under Mobile Computing]({{ '/papers/synergetic-state-evolution-mobile-computing/' | relative_url }}). Technical report 1995, the author's earlier proposal for peer-to-peer replica evolution among mobile hosts, with human-inspired dissemination and loose and strict commits.
- [MobiScape: WWW Browsing under Disconnected and Semi-Connected Operation]({{ '/papers/mobiscape-www-browsing-disconnected/' | relative_url }}). Portuguese National WWW Conference 1995, with Victor Fonte, Francisco Moura and Rui Oliveira, on proxy-based caching and hoarding of web documents for mobile hosts.
- [A Human Centered Perspective for Mobile Information Sharing and Delivery]({{ '/papers/human-centered-mobile-information-sharing/' | relative_url }}). ECOOP '96 Workshop on Mobility and Replication, with António Sousa, José Orlando Pereira, Rui Oliveira and Francisco Moura, on the GIM system: replicated objects spread epidemically among mobile hosts, with concurrent revisions merged by the application.
- [Specification of Convergent Abstract Data Types for Autonomous Mobile Computing]({{ '/papers/convergent-abstract-data-types-mobile-computing/' | relative_url }}). Technical report 1997, with Francisco Moura, an early formulation of convergent data types whose replicas form a join semi-lattice under autonomous fork and join.
- [Causality in Autonomous Mobile Systems]({{ '/papers/causality-autonomous-mobile-systems/' | relative_url }}). ERSADS 1999, later work on causality among data replicas that mobile nodes create, duplicate and merge freely.
- [Using Structural Characteristics for Autonomous Operation]({{ '/papers/structural-characteristics-autonomous-operation/' | relative_url }}). ACM SIGOPS Operating Systems Review 1999, on convergent data components for replicas shared by autonomous mobile devices.
- [Panasync: Dependency Tracking among File Copies]({{ '/papers/panasync-dependency-tracking-file-copies/' | relative_url }}). ACM SIGOPS European Workshop 2000, also on data moved between disconnected machines.
