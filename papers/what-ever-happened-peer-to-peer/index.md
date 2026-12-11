---
layout: paper
title: "What Ever Happened to Peer-to-Peer Systems?"
description: "A Communications of the ACM column (first written for BLOG@CACM as 'The Legacy of Peer-to-Peer Systems') on what became of peer-to-peer technology after the file-sharing era. Search and lookup moved from Gnutella's flooding and Freenet's content hash keys to DHTs (Chord, CAN, Pastry, Tapestry), and Kademlia now underpins BitTorrent, Ethereum and IPFS. Amazon's Dynamo turned DHTs into a zero-hop, high-availability design behind NoSQL stores such as Cassandra and Riak. Free riding exposed the lack of incentives, which blockchains later supplied with hash chains, Sybil resistance and coins."
authors: ["Carlos Baquero"]
venue: "Communications of the ACM"
venue_type: journal
volume: 66
issue: 3
firstpage: 14
lastpage: 15
year: 2023
pub_date: "2023/03"
publisher: "ACM"
doi: "10.1145/3579633"
pdf: /pdf/baquero2023-whatever-happened-p2p-cacm-authorversion.pdf
pdf_version: "Author's version (December 2022), written for BLOG@CACM under the title \"The Legacy of Peer-to-Peer Systems\", with ACM's author-version notice. The two-page print column is an edited version. Same file as in the INESC TEC repository."
other_versions:
  - label: "Copy in the INESC TEC repository (handle 123456789/14812)"
    url: "https://repositorio.inesctec.pt/handle/123456789/14812"
keywords: ["peer-to-peer systems", "P2P", "distributed hash tables", "Kademlia", "Chord", "Freenet", "Gnutella", "Dynamo", "NoSQL", "Cassandra", "free riding", "incentives", "blockchain", "Bitcoin", "history of computing"]
abstract_heading: "Overview (the column has no abstract; written for this page)"
abstract: |
  Peer-to-peer (P2P) systems became famous around 2000 for file sharing, and the term has almost disappeared from use since. The technology did not: it evolved and specialized. This column traces that legacy. It covers decentralized search and lookup, from flooding to distributed hash tables and Kademlia. It covers high availability, from end-user P2P networks to Dynamo-style data-center stores. It covers the free-rider problem and the missing incentives. And it covers hash chains and blockchains, which supply those incentives through coins.
bibtex: |
  @article{Baquero23cacm,
    author    = {Carlos Baquero},
    title     = {What Ever Happened to Peer-to-Peer Systems?},
    journal   = {Communications of the ACM},
    volume    = {66},
    number    = {3},
    pages     = {14--15},
    year      = {2023},
    doi       = {10.1145/3579633}
  }
---

## Summary

Around 2000, **peer-to-peer (P2P)** systems such as Napster, Gnutella and Freenet made direct file sharing popular and changed the music and film industries; subscription services are, in part, a consequence. Google Trends shows the term **almost vanishing** since. The column argues that the technology did not vanish but **evolved and specialized**: much of the fabric of modern data centers ("web 2.0") and blockchains ("web 3.0") comes from P2P research.

- **Search and lookup.**
  - Gnutella searched by **flooding**, without ranking, and was easy to spam.
  - Freenet introduced **content hash keys** to verify content, and keyword-signed keys. Its small-world topology had short paths, but routing could not reliably find them with local information.
  - **Distributed hash tables** (Chord, CAN, Pastry, Tapestry) added locality, giving log(N) routing with log(N) contacts per node. They were hard to keep stable under churn.
  - **Kademlia** made this simple and robust, with XOR distance, symmetric topologies and parallel lookups. Variants of it now support **BitTorrent, Ethereum and IPFS**.
- **High availability.**
  - Early P2P systems and centralized SQL servers both struggled with availability, at opposite ends of the design space.
  - **Amazon's Dynamo** (2007) brought DHTs and eventual consistency into the data center, with hundreds of powerful nodes and a **zero-hop DHT**. It shaped the NoSQL wave: Voldemort, Riak and **Cassandra**.
- **Free riders.** Users left once their downloads finished, refused to forward queries or lied about uptime. Quotas and random block ordering helped, but P2P systems lacked a real **incentive mechanism**.
- **Chains and hashes.** Hashes already certified content in early P2P systems. **Bitcoin** chained them into a P2P timestamp server.
  - Proof of work or proof of stake counters **Sybil attacks**.
  - Coins supply the missing **incentive** to keep the network running.
  - Blockchains may be the continuation of the P2P revolution; their lasting legacy will be clearer in another 20 years.

## Cite this paper for

- **The legacy of peer-to-peer research**: how DHTs, Kademlia and P2P ideas live on in BitTorrent, IPFS, Ethereum and data-center stores.
- **The line from DHTs to Dynamo's zero-hop design and NoSQL databases** such as Cassandra and Riak.
- **The view that blockchains supplied the incentives early P2P systems lacked** against free riding.

## Related papers (Carlos Baquero and co-authors)

- [Is Having AI Generate Text Cheating?]({{ '/papers/is-having-ai-generate-text-cheating/' | relative_url }}). Communications of the ACM 2022, another column by the author, on co-writing with GPT-3.
- [A Year Embedded in the Crypto-NFT Space]({{ '/papers/year-embedded-crypto-nft-space/' | relative_url }}). Communications of the ACM 2023, a first-hand look at the crypto and NFT scene built on these blockchains.
- [Towards Peer-to-Peer Content Indexing]({{ '/papers/towards-p2p-content-indexing/' | relative_url }}). ACM SIGOPS Operating Systems Review 2003, research from the P2P era this column looks back on.
- [Implementing Range Queries with a Decentralized Balanced Tree over Distributed Hash Tables]({{ '/papers/range-queries-decentralized-balanced-tree-dht/' | relative_url }}). NBiS 2007, richer queries over DHTs.
- [Search Optimizations in Structured Peer-to-Peer Systems]({{ '/papers/search-optimizations-structured-p2p/' | relative_url }}). WETICE 2009, search over structured P2P overlays.
