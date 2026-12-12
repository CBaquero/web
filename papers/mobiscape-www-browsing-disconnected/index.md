---
layout: paper
title: "MobiScape: WWW Browsing under Disconnected and Semi-Connected Operation"
description: "Paper at the Portuguese National WWW Conference (Braga, July 1995) on MobiScape, a system for web browsing from mobile hosts over slow, expensive dial-up links and while disconnected. Two cooperating HTTP proxies, one on the mobile host and one on a fixed support station, intercept the browser's traffic through the standard proxy interface, so no browser, server or proxy is modified. The link between them can be compressed. Each side has a cache server with a dynamic LRU level and a per-user profiling level, filled by a background profiler that re-fetches user-listed URLs at user-set refresh periods. The support station's large profile keeps documents nearby and fresh; the mobile host's smaller profile, a subset of it, hoards documents for disconnected use. Implemented in C on Linux notebooks."
authors: ["Carlos Baquero", "Victor Fonte", "Francisco Moura", "Rui Oliveira"]
venue: "Primeira Conferência Nacional de WWW (Portuguese National WWW Conference), Braga, Portugal, July 1995"
venue_type: conference
year: 1995
pub_date: "1995/07"
pdf: /pdf/baquero1995-mobiscape-www-browsing-disconnected-authorversion.pdf
pdf_version: "Authors' version, re-distilled from the original PostScript so the text is searchable, with a notice of the conference. (An April 1995 extended abstract was the conference submission; the full paper supersedes it.)"
keywords: ["mobile computing", "World Wide Web", "disconnected operation", "semi-connected operation", "HTTP proxy", "web caching", "hoarding", "prefetching", "user profiles", "compression", "support station", "mobile host"]
abstract: |
  Although WWW browsers such as Netscape already offer some support for operation under low bandwidth connections, this is still unsuited for mobile environments. In contrast to fixed networks, here connection time is usually expensive and thus clients cannot afford long sessions.

  MobiScape uses the proxy interface present on modern navigation tools. It intercepts the HTTP data flow, compresses it, and applies caching, hoarding and prefetching policies to both the mobile host and its support station. The Support Station proxy keeps a given subset of remote documents in local store and up-to-date; occasionally it will prefetch. The Mobile Host proxy will hoard according to its profile, trying to minimize the need for a connection. The system also maximizes the use of the cache by using dynamic caching policies.

  No modifications were made to the existing HTTP server, proxies or browsers.
bibtex: |
  @inproceedings{BFMO95,
    author    = {Carlos Baquero and Victor Fonte and Francisco Moura and Rui Oliveira},
    title     = {{MobiScape}: {WWW} Browsing under Disconnected and Semi-Connected Operation},
    booktitle = {Primeira Confer{\^e}ncia Nacional de {WWW}},
    address   = {Braga, Portugal},
    month     = jul,
    year      = {1995}
  }
---

## Summary

In 1995, a mobile user on a dial-up link paid for connection time and couldn't wait for a long document from a slow server. Shared web caches didn't help, because their LRU policies are shared by all users and offer no per-user guarantee. Browsers offered no real support for working offline. **MobiScape** addresses both problems for browsing from a notebook or PDA.

- **Architecture.**
  - The **Mobile Host (MH)** connects occasionally to a fixed **Support Station (SS)** with a permanent Internet connection.
  - HTTP traffic is intercepted twice, by an **MH proxy** and an **SS proxy**, using only the browsers' **standard proxy interface**. No browser, server or proxy is modified.
  - Replies between SS and MH can be **compressed**, depending on the link.
- **Two-tier caching.** Each side runs a cache server with:
  - a **dynamic level**: LRU, storing every newly fetched document;
  - a **profiling level**: documents the user wants always cached, kept fresh by a background **profiler**. The profiler follows a user script of URLs, each with its own refresh period, since the web offers no cache invalidation. It checks headers before fetching.
- **Profiles on each side.**
  - The **SS profile** is large: documents the user wants *nearby*, cheap to keep fresh over the fixed network.
  - The **MH profile** is a smaller subset: documents to **hoard** for disconnected operation, such as FAQs, manuals and tutorials.
  - Knowing what the SS holds tells the user how costly a missing document will be.
  - On the MH, an old version is replaced only after the new one has fully arrived.
- **Implementation.** Written in C, as three independent Unix processes per side: per-request proxies, a stateful multi-level cache server, and the profiler. The authors used it on Linux notebooks over dial-up PPP.
- **Related work and open issues.** The paper compares MobiScape with Mobisaic, DATAMAN and MIT's dynamic documents. Open issues: how far profilers should prefetch by following links, and the load that careless or fully automatic profiles would put on the web. It also notes that a personal profiled cache could suit desktop users.

## Cite this paper for

- **Proxy-based support for mobile web browsing** with no changes to browsers or servers: cooperating mobile-host and support-station proxies with compression.
- **User-profiled caching, hoarding and prefetching** with per-URL refresh periods, as an early approach to offline web access.
- **Two-tier mobile caching** that separates a large, always-fresh support-station cache from a small hoard on the mobile host.

## Related papers (Carlos Baquero and co-authors)

- [A Human Centered Perspective for Mobile Information Sharing and Delivery]({{ '/papers/human-centered-mobile-information-sharing/' | relative_url }}). ECOOP '96 workshop, on information sharing among disconnected and semi-connected mobile hosts.
- [Indirect Calls: Remote Invocations on Loosely Coupled Systems]({{ '/papers/indirect-calls-loosely-coupled-systems/' | relative_url }}). Technical report 1996, on communication for intermittently connected mobile hosts by interposing on an existing system without modifying it.
