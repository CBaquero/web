---
layout: paper
title: "A Portable Lightweight Approach to NFS Replication"
description: "ROSE '94 paper on repNFS, a replicated NFS service that needs no kernel changes and no changes to the NFS protocol or to standard NFS clients. A thin user-level layer is placed in front of the stock server daemons: they are re-registered under new RPC numbers, and repNFS daemons take their place. The primary server answers reads and forwards each update, with translated file handles and the client's credentials, to the secondary replicas. Clients use the AMD automounter, which detects a failed primary and remounts from the next server. Persistent black lists track stale replicas, and recovery replays a pathname-based log of idempotent NFS operations after a tree comparison. Andrew-benchmark results show negligible read overhead (2.5–2.8%) but large update overhead from sequential synchronous writes to replicas (18% to 110% overall for 1 to 3 servers)."
authors: ["Raquel Menezes", "Carlos Baquero", "Francisco Moura"]
venue: "ROSE '94: GURU's 1994 Open Systems Conference (November 1994)"
venue_type: conference
year: 1994
firstpage: "174"
lastpage: "183"
pub_date: "1994/11"
pdf: /pdf/menezes1994-portable-lightweight-nfs-replication-rose-authorversion.pdf
pdf_version: "Authors' version, re-distilled from the original PostScript so the text is searchable (the fi and fl ligatures drop out of extracted text), with a notice of the published version."
other_versions:
  - label: "Copy in RepositóriUM (University of Minho), hdl 1822/38080"
    url: "https://hdl.handle.net/1822/38080"
keywords: ["NFS", "file system replication", "high availability", "primary-backup replication", "fault tolerance", "automounter", "AMD", "RPC interception", "file handle translation", "replica recovery", "distributed file systems", "Andrew benchmark"]
abstract: |
  Under normal circumstances, NFS provides transparent access to remote file systems. Nevertheless, a failure on a single file server compromises the operation of all clients, and thus various replication schemes have been devised to increase file system availability. The approach described in this paper is lightweight in the sense that it strives to make no changes to the NFS protocol nor to the standard NFS client and server code. Rather, a thin layer is introduced between the clients and the original server daemons, which intercepts all NFS requests and propagates the updates to the replicas. Replication is hidden under a primary-secondary update policy and an improved automounter. If the primary server fails, the automounters elect a new primary and remount the relevant file systems. Secondary server failures remain unnoticed by the clients. A prototype version is operational and preliminary results under the Andrew benchmark are presented. The figures obtained show that while read overhead is negligible, the performance of updates is at present impaired by the naive synchronous multi-server write operation.
bibtex: |
  @inproceedings{MBM94,
    author    = {Raquel Menezes and Carlos Baquero and Francisco Moura},
    title     = {A Portable Lightweight Approach to {NFS} Replication},
    booktitle = {ROSE'94: GURU's 1994 Open Systems Conference},
    month     = nov,
    pages     = {174--183},
    year      = {1994}
  }
---

## Summary

With NFS, a single failed file server blocks all its clients. Systems such as Coda, Locus and Echo get high availability with their own file systems and kernels. RNFS, Deceit and Ficus keep the NFS protocol but modify clients or server daemons. **repNFS** aims for the same availability while changing **almost nothing**: no kernel changes, the standard NFS protocol, and stock clients and servers. That makes it portable across heterogeneous Unix networks.

- **Client-side failover.** Clients use the **AMD automounter**, which keeps monitoring a group of servers. When the current server fails, it removes the affected mounts and remounts from the next server, by preset weights. This also discards stale file handles cached by clients.
- **Server-side interception.**
  - The stock mountd and nfsd are re-registered under **new RPC numbers**, changing only two numbers in the publicly available Linux NFS daemons, which also ran on SunOS 4.1.3.
  - repNFS daemons take the standard numbers and intercept every request.
- **Primary-secondary updates.** Department statistics over five months showed only about 10% of NFS operations were updates. The server elected by AMD is the **primary**: it serves reads locally and forwards each update to the secondaries.
  - Each server issues its own file handles, so the primary keeps a table mapping handles, and full path names, across replicas.
  - Forwarded requests carry the original client's credentials.
  - Because forwarded packets differ per server, updates are sent as separate RPCs rather than broadcast.
- **Groups.** Replication groups are disjoint and described in a shared AMD map.
- **Failure handling and recovery.**
  - Each server keeps a persistent **black list** with the state of its group's servers. Restarted servers stay in **recovery mode**, invisible to AMD, until brought up to date.
  - Recovery first starts **logging** updates for the recovering server, with path names standing in for its file handles. It then compares the two file trees by timestamp, copying whole files, and **replays the log**. Replaying is safe because **NFS operations are idempotent**.
  - After a total group failure, a fixed server collects time-stamped black-list entries to find the most recent state.
- **Results (Andrew benchmark).**
  - Read-dominated phases cost **2.5–2.8% more than native Sun NFS** with one to three replicas.
  - Overall overhead was **18%, 86% and 110%** for one to three servers, because updates go to the replicas as **sequential synchronous RPCs**. Parallel updates were expected to bring this down to about 18%.

## Cite this paper for

- **Replicating NFS without kernel or protocol changes:** interposing a user-level layer by re-registering the stock server daemons' RPC numbers, with automounter-based client failover.
- **Primary-secondary NFS replication** with file-handle translation, persistent stale-replica lists, and log-based recovery that relies on idempotent NFS operations.
- **An early measurement of replication overhead on NFS:** negligible for reads, dominated by synchronous multi-server writes.

## Related papers (Carlos Baquero and co-authors)

- [A Human Centered Perspective for Mobile Information Sharing and Delivery]({{ '/papers/human-centered-mobile-information-sharing/' | relative_url }}). ECOOP '96 workshop, later work on replication for disconnected and semi-connected mobile hosts in the AMIGOS project.
- [Panasync: Dependency Tracking among File Copies]({{ '/papers/panasync-dependency-tracking-file-copies/' | relative_url }}). ACM SIGOPS European Workshop 2000, later work on replicated files, tracking lineage and causality among file copies.
