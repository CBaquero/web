---
layout: paper
title: "A Year Embedded in the Crypto-NFT Space"
description: "A Communications of the ACM column reporting a distributed-systems researcher's year inside the crypto and NFT scene. It covers wallets, key generation from mnemonic word lists and exchanges, and how NFTs record ownership of digital items. Owning an NFT confers few rights unless a licence says so, and the artwork is usually stored off-chain, often by URL without a checksum. It also covers profile-picture collections, rarity and hype, and a small art community that uses smart-contract royalties on resales. The verdict is ambivalent: much deception and many Ponzi-like schemes, but also artists regaining some control."
authors: ["Carlos Baquero"]
venue: "Communications of the ACM"
venue_type: journal
volume: 66
issue: 9
firstpage: 8
lastpage: 9
year: 2023
pub_date: "2023/09"
publisher: "ACM"
doi: "10.1145/3607876"
pdf: /pdf/baquero2023-crypto-nft-space-cacm-authorversion.pdf
pdf_version: "Author's version (April 2023), subtitled \"From Digital Ownership to Artistic Communities\", with ACM's author-version notice. The two-page print column is an edited version. Same file as in the INESC TEC repository."
other_versions:
  - label: "Copy in the INESC TEC repository (handle 123456789/14817)"
    url: "https://repositorio.inesctec.pt/handle/123456789/14817"
keywords: ["NFT", "non-fungible tokens", "cryptocurrency", "blockchain", "Ethereum", "Tezos", "crypto wallets", "digital ownership", "copyright", "IPFS", "smart contracts", "royalties", "digital art", "Web 3.0"]
abstract_heading: "Overview (the column has no abstract; written for this page)"
abstract: |
  Prompted by press questions in late 2021, the author spent about a year taking part in the crypto and NFT scene under a new online persona. The column reports how it works in practice: wallets and keys, exchanges, what NFTs actually confer, and where the media they point to is stored. It also describes the culture around profile-picture collections and a smaller community of digital artists. The verdict is ambivalent: plenty of deception, but also a technology that lets some artists connect with their audience and keep some control over their work.
bibtex: |
  @article{Baquero23nft,
    author    = {Carlos Baquero},
    title     = {A Year Embedded in the Crypto-NFT Space},
    journal   = {Communications of the ACM},
    volume    = {66},
    number    = {9},
    pages     = {8--9},
    year      = {2023},
    doi       = {10.1145/3607876}
  }
---

## Summary

In December 2021, during the NFT price boom, the author declined press questions about the phenomenon: the theory (consensus, Byzantine fault tolerance) was familiar, the actual scene was not. So the author created a new Twitter persona and spent about a year **inside the crypto-NFT space**. The column reports what that year revealed.

- **Getting set up.**
  - Users create wallets, write down **mnemonic word lists** (BIP39) from which key pairs are deterministically derived, and log in to sites by scanning QR codes with their wallet.
  - On Ethereum, the public key comes from the private key by elliptic-curve cryptography, and the wallet address is a hash of the public key.
  - Funds arrive through **exchanges** (Coinbase, Binance) that bridge to banks and cards, or are stolen by compromising keys or by ransomware: the dark side of anonymity.
  - Many users probably follow recipes without understanding the security trade-offs.
- **What an NFT is, and is not.**
  - A non-fungible token is a unique ledger entry with metadata, whose transfers mimic trading physical objects.
  - **Owning an NFT confers few rights by itself.** The creator decides what licence, if any, passes to buyers; even printing or exhibiting is not guaranteed.
  - The media is usually **stored off-chain**, either at a URL, often with no content checksum (so it can disappear or change), or in a P2P store such as IPFS.
- **Profile pictures, vanity and utility.**
  - CryptoPunks (2017) and later profile-picture (PFP) collections reached house-like prices through rarity and fame.
  - Some NFTs gain utility as membership cards, discounts or in-game items, and Twitter displayed owned NFTs as framed profile pictures.
  - Countless new collections are pitched like lottery tickets, in a culture of WAGMI ("we're all gonna make it") and FOMO (fear of missing out).
- **A bright corner.**
  - A smaller **art community**, often artists collecting each other's work, trades one-of-one pieces, sometimes shown in 3D or VR galleries.
  - Smart contracts let the artist set a **royalty on secondary sales** that is paid automatically, giving artists control that physical art rarely allows.
- **Verdict.** Ambivalent: a high share of Ponzi schemes and deception, but also artists using the technology to reach their audience and regain some control. Whether it is a fad or a way forward remains to be seen.

## Cite this paper for

- **A first-hand, participant view of the NFT ecosystem** from a distributed-systems researcher.
- **The gap between NFT "ownership" and actual rights**: licences decided by creators, and off-chain media often linked without checksums.
- **Smart-contract royalties on secondary sales** as a new mechanism for digital artists.

## Related papers (Carlos Baquero and co-authors)

- [Is Having AI Generate Text Cheating?]({{ '/papers/is-having-ai-generate-text-cheating/' | relative_url }}). Communications of the ACM 2022, another column by the author, on co-writing with GPT-3.
- [What Ever Happened to Peer-to-Peer Systems?]({{ '/papers/what-ever-happened-peer-to-peer/' | relative_url }}). Communications of the ACM 2023, which places blockchains in the lineage of peer-to-peer systems.
