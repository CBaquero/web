---
layout: paper
title: "Forby: Providing Groupware Features Relying on Distributed File System Event Dissemination"
description: "Users resist switching to collaborative applications. Forby adds groupware features to unmodified applications by combining operating-system file-system monitoring (inotify, FSEvents, Win32, via JNotify) with filtering and peer-to-peer epidemic event dissemination that handles private networks and disconnection. Three applications are built on it: version-control awareness, automatic directory replication and a voting system."
authors: ["Pedro Sousa", "Nuno Preguiça", "Carlos Baquero"]
venue: "Groupware: Design, Implementation, and Use (CRIWG 2009)"
venue_type: conference
series: "Lecture Notes in Computer Science"
volume: 5784
firstpage: 158
lastpage: 173
year: 2009
pub_date: "2009/09"
publisher: "Springer"
doi: "10.1007/978-3-642-04216-4_13"
pdf: /pdf/sousa2009-forby-criwg-authorversion.pdf
pdf_version: "Authors' accepted manuscript (camera-ready of June 2009), with the Springer notice."
keywords: ["groupware", "awareness", "file system monitoring", "inotify", "event dissemination", "peer-to-peer", "epidemic dissemination", "version control", "replication", "CSCW"]
abstract: |
  Intensive research and development has been conducted in the design and creation of groupware systems for distributed users. While for some activities, these groupware tools are widely used, for other activities the impact in the groupware community has been smaller and can be improved. One reason for this fact is that the mostly common used applications do not support collaborative features and users are reluctant to change to a different application. In this paper we discuss how available file system mechanisms can help to address this problem. In this context, we present Forby, a system that allows to provide groupware features to distributed users by combining filesystem monitoring and distributed event dissemination. To demonstrate our solution, we present three systems that rely on Forby for providing groupware features to users running unmodified applications.
bibtex: |
  @inproceedings{SousaPB09,
    author    = {Pedro Sousa and Nuno Pregui{\c{c}}a and Carlos Baquero},
    title     = {Forby: Providing Groupware Features Relying on Distributed File System Event Dissemination},
    booktitle = {Groupware: Design, Implementation, and Use, 15th International Workshop, {CRIWG} 2009},
    series    = {Lecture Notes in Computer Science},
    volume    = {5784},
    pages     = {158--173},
    publisher = {Springer},
    year      = {2009},
    doi       = {10.1007/978-3-642-04216-4_13}
  }
---

## Summary

Groupware features such as awareness for cooperative editing are rarely used, partly because people will not give up their usual single-user applications. Forby offers an **application-independent** route: it infers user activity from **file-system events** and shares it among the group. This works with any application, but only for activity that touches the file system, so the paper presents it as a complement to other approaches, not a replacement.

- **File-system mechanisms.** The paper surveys **notification** mechanisms and **interception** mechanisms.
  - Notification: Win32 change notifications, Mac OS X FSEvents, Linux inotify, and JNotify in Java. These are light and easy to program.
  - Interception: library interposition, FUSE, and Windows Installable File System. These are more powerful but add delay and complexity.
  - Forby uses notification.
- **Monitoring component.** It has three parts:
  - an activity monitor, built on JNotify for Windows and Linux, that turns raw events into FSEvents;
  - an application-defined **event filter**, with reusable base filters, that for example collapses open, write, write, close into one "file modified" event;
  - an event manager that delivers the filtered events to the application.
- **Dissemination component.** It is epidemic, over a **peer-to-peer dissemination tree**.
  - **Minimal infrastructure.** Peers find the group through a rendezvous point, which can be an existing CVS/svn server, an IMAP mail account, or a Pastry DHT.
  - **Private networks.** Nodes behind NAT form a private tree under a leader, which bridges to a public node, or polls a shared repository when no public node is reachable.
  - **Recovery.** Best-effort delivery is backed by event repositories. Peers exchange **version-vector** summaries to detect missing events and fetch them from the repository or from other peers.
  - **Obsolete events.** Applications can declare that a newer event makes an older one obsolete, so stale events are neither propagated nor stored.
  - **Replies.** Messages can be sent back along an event's reverse path.
- **Applications built on Forby.**
  - **Awareness for version control:** a pop-up warns a user who opens a file that someone else has modified but not yet committed. It works in any editor; the example uses gedit.
  - **Automatic directory replication:** replicas of a workspace kept up to date and converging.
  - **Voting:** voting by editing request and ballot files.
- **Overhead.** File operations slowed down by an amount that was barely measurable, thanks to kernel-supported notification, unlike interception.

## Cite this paper for

- **Groupware for unmodified applications** through operating-system file-system event monitoring combined with event dissemination.
- **Low-infrastructure peer-to-peer event dissemination** for small groups: an existing CVS/svn or IMAP server as rendezvous point and repository, bridging of private networks, version-vector anti-entropy, and suppression of obsolete events.
- **File-activity-based awareness for version control** that works in any editor.

## Related papers (Carlos Baquero and co-authors)

- [Mobile Transaction Management in Mobisnap]({{ '/papers/mobile-transaction-management-mobisnap/' | relative_url }}). ADBIS-DASFAA 2000, an earlier collaboration with Nuno Preguiça.
