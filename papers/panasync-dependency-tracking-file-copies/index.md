---
layout: paper
title: "Panasync: Dependency Tracking among File Copies"
description: "Panasync gives ordinary file copying a notion of lineage and causality. Files can be created, duplicated (for backups, versions or replicas on removable media) and joined. Each file carries an autonomous time-stamp, built without global replica identifiers, so any two copies can be compared: unrelated, one dominating the other, or concurrent. Joins remove dominated copies, detect concurrent changes and ask for a merge that then dominates both branches. Identity survives renames, and MD5 digests detect modifications. It is the motivating system for version stamps."
authors: ["Paulo Sérgio Almeida", "Carlos Baquero", "Victor Fonte"]
venue: "Proceedings of the 9th ACM SIGOPS European Workshop (EW 9): Beyond the PC, New Challenges for the Operating System"
venue_type: conference
firstpage: 7
lastpage: 12
year: 2000
pub_date: "2000/09/17"
publisher: "ACM"
doi: "10.1145/566726.566729"
pdf: /pdf/almeida2000-panasync-ew-authorversion.pdf
pdf_version: "Authors' version, re-rendered from the original LaTeX output so the text is searchable, with ACM's author-version notice. Its layout and content match the copy in the University of Minho repository (RepositóriUM)."
other_versions:
  - label: "Copy in RepositóriUM (University of Minho), hdl 1822/37952 (bitmap fonts, text not extractable)"
    url: "https://hdl.handle.net/1822/37952"
keywords: ["file replication", "file versioning", "dependency tracking", "causality", "version vectors", "autonomous time-stamps", "optimistic replication", "mobile computing", "transportable media", "file systems"]
abstract: |
  File copying is frequently used to implement ad hoc management of file replicas, backups and versions. Such tasks can be assisted by appropriate applications, at the expense of introducing some restrictions to the usage patterns. In particular, this is the case of interactions involving disconnected machines and transportable media. Panasync tries to support these actions by introducing a set of commands for file copying and re-integration that complement the file-system commands and provide support for dependency analysis among time-stamp assisted files.
bibtex: |
  @inproceedings{AlmeidaBF00,
    author    = {Paulo S{\'{e}}rgio Almeida and Carlos Baquero and Victor Fonte},
    title     = {Panasync: dependency tracking among file copies},
    booktitle = {Proceedings of the 9th {ACM} {SIGOPS} European Workshop: Beyond the {PC}: New Challenges for the Operating System},
    pages     = {7--12},
    publisher = {{ACM}},
    year      = {2000},
    doi       = {10.1145/566726.566729}
  }
---

## Summary

People routinely use plain **file copying** for very different purposes: backups, versions, branching a project, or carrying replicas on floppies and zip disks between machines. The file system cannot tell these intents apart, so users track the relationships by hand, through file names and directories. Version control and replicated file systems help, but they need a central or pre-configured setup and a fixed set of replicas or volumes. That does not fit mobile users who create copies **autonomously**.

- **Panasync files (pfiles).** Ordinary files extended with a **time-stamp** attribute. Three operations complement the usual ones:
  - **new** creates a pfile and starts a new **lineage**.
  - **duplicate** (`panadup`) creates an equivalent copy in the same lineage.
  - **join** (`panajoin`) compares two pfiles and acts on the result:
    - different lineages: abort;
    - one dominates the other: keep the dominating content;
    - concurrent changes: warn and ask for a merged content, which then **dominates everything both branches dominated**.
  - Joins can also apply to whole subtrees, and a two-way synchronization command keeps two copies equal.
- **Autonomous time-stamps.** Vector time-stamps need volume or replica identifiers, which rules out replicas in the same directory and copies of copies on transportable media. Panasync builds replica identity **recursively from local information** (building on earlier work on autonomous causality), so the number of replicas is unbounded. Copies that were just duplicated get distinct but equivalent stamps until one of them changes.
- **Example scenarios.** Copies moving between a local disk, a floppy and a zip disk are reconciled. In one scenario a branch simply dominates; in another, concurrent edits are detected and merged with `sdiff`.
- **Design.**
  - Portable command-line tools first, with possible file-system integration later.
  - Names are only a convenience: a pfile identifier is mapped to the current name, so renames keep identity.
  - **MD5 digests** detect content changes, rather than unreliable modification times.
  - An external format lets pfiles pass through systems without Panasync support.

## Cite this paper for

- **Tracking causal dependencies among file copies made autonomously**, including copies of copies on removable media, without central coordination or a fixed set of replicas.
- **The need for identity-free (autonomous) time-stamps** that order file versions: the motivation that led to version stamps.
- **Lineage-aware copy and join operations** (duplicate, join with domination and conflict detection) as a lightweight alternative to version control for file replication.

## Related papers (Carlos Baquero and co-authors)

- [ID Generation in Mobile Environments]({{ '/papers/id-generation-mobile-environments/' | relative_url }}). CSMU 2006 poster, which compares Panasync's distributed ID creation with UUIDs and centralized schemes for mobile systems.
- [Towards Efficient Time-stamping for Autonomous Versioning]({{ '/papers/time-stamping-autonomous-versioning/' | relative_url }}). EPCM'99, with Paulo Sérgio Almeida, an early sketch of decentralized versioning in which forks and joins refine and sum boolean expressions that simplify on convergence.
- [FEW: File Management for Portable Devices]({{ '/papers/few-file-management-portable-devices/' | relative_url }}). IWSSPS 2005, with Nuno Preguiça and others, a replicated file system design for portable storage that relies on autonomous version tracking such as version stamps.
- [Version Stamps — Decentralized Version Vectors]({{ '/papers/version-stamps/' | relative_url }}). ICDCS 2002, the autonomous time-stamping mechanism developed for Panasync.
- [Causality in Autonomous Mobile Systems]({{ '/papers/causality-autonomous-mobile-systems/' | relative_url }}). ERSADS 1999, the earlier work on autonomous causality that Panasync builds on.
- [Improving on Version Stamps]({{ '/papers/improving-on-version-stamps/' | relative_url }}). RDDS 2007, a more compact successor to version stamps.
- [Interval Tree Clocks: A Logical Clock for Dynamic Systems]({{ '/papers/interval-tree-clocks/' | relative_url }}). OPODIS 2008, the later fork-event-join logical clock.
