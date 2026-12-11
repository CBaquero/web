---
layout: paper
title: "Pondering the Ugly Underbelly, and Whether Images Are Real"
description: "A Communications of the ACM column pairing two BLOG@CACM posts. In 'All Photos Are Fake Until Proven Real', Carlos Baquero argues that AI image generation (illustrated with DALL-E 3 images) means photos should no longer be assumed to show reality. Value should come from who certifies an image, as with signed documents. Watermarking (Google SynthID, US voluntary AI commitments) and AI-image detectors are partial, arms-race measures. Cryptographic content provenance from the camera onwards (C2PA) and critical thinking are the stronger defences. In 'Cook-Levin: The Ugly Underbelly is Good for Us', Robin K. Hill argues that teaching the full, laborious proof of the Cook-Levin theorem shows students the nature of computability."
authors: ["Robin K. Hill", "Carlos Baquero"]
venue: "Communications of the ACM"
venue_type: journal
volume: 67
issue: 3
firstpage: 8
lastpage: 10
year: 2024
pub_date: "2024/03"
publisher: "ACM"
doi: "10.1145/3639711"
pdf: /pdf/baquero2023-all-photos-fake-cacm-authorversion.pdf
pdf_version: "Author's version (October 2023) of Carlos Baquero's half only, the BLOG@CACM post \"All Photos Are Fake Until Proven Real\", converted to PDF from the author's Word file (the authors retain copyright). Robin K. Hill's half is not hosted here. The print is the same text, copy-edited."
other_versions:
  - label: "Copy in the INESC TEC repository (handle 123456789/15250)"
    url: "https://repositorio.inesctec.pt/handle/123456789/15250"
keywords: ["AI-generated images", "deepfakes", "misinformation", "photography", "watermarking", "SynthID", "AI image detection", "content provenance", "C2PA", "digital signatures", "Cook-Levin theorem", "NP-completeness", "Turing machines", "teaching proofs"]
abstract_heading: "Overview (the column has no abstract; written for this page)"
abstract: |
  This column pairs two BLOG@CACM posts. Carlos Baquero's "All Photos Are Fake Until Proven Real" argues that, with generative AI, photographs should be presumed fake unless their provenance is certified. It weighs watermarking and AI-image detection against cryptographic provenance chains such as C2PA. Robin K. Hill's "Cook-Levin: The Ugly Underbelly is Good for Us" defends teaching the full, detailed proof of the Cook-Levin theorem as the way students come to understand what a Turing machine is.
bibtex: |
  @article{HillB24,
    author    = {Robin K. Hill and Carlos Baquero},
    title     = {Pondering the Ugly Underbelly, and Whether Images Are Real},
    journal   = {Communications of the ACM},
    volume    = {67},
    number    = {3},
    pages     = {8--10},
    year      = {2024},
    doi       = {10.1145/3639711}
  }
---

## Summary

BLOG@CACM columns in the print edition combine selected posts. This one pairs a post by **Robin K. Hill** (10 December 2023) with one by **Carlos Baquero** (1 November 2023).

**"All Photos Are Fake Until Proven Real" (Carlos Baquero).**

- **The shift.** We do not expect paintings to show reality, but we still expect photographs to. That is changing fast.
  - Genuine photos from conflicts have been labelled fake by AI detectors, and obvious fakes have circulated as genuine.
  - The column's own illustrations (a tornado in a desert and Eve with the apple) were made in minutes on a smartphone with **DALL-E 3**.
  - Boris Eldagsen won, then declined, a Sony World Photography Award with an AI image: "Promptography" versus photography.
- **Change the default.** Assume photographic content (including video) is not necessarily real. As with a PhD certificate, which anyone can fake as a PDF, value comes from **who signs for the content**, just as a paper gains value from peer review. Photography's certification component has long been neglected.
- **Watermarking and detection.**
  - The July 2023 voluntary commitments by major AI companies to the US Administration include watermarking, and Google's **SynthID** claims watermarks that survive screenshots, rotation and resizing.
  - But sophisticated users and state actors can run their own unwatermarked generators.
  - Detectors make false positives and false negatives, an **arms race** like locks versus lockpickers.
- **Provenance and authenticity.** The stronger approach certifies genuine content.
  - Cameras **cryptographically sign** the image and its context, and each later processing step adds a signature to a **chain of provenance**. **C2PA** provides standards and a consumer-visible icon.
  - Provenance also counters the older trick of re-captioning real photos from another time or place. Users already verify website certificates and PDF signatures.
- **Critical thinking** remains the most essential tool: corroborate with multiple sources, because "extraordinary claims require extraordinary evidence" (Carl Sagan).

**"Cook-Levin: The Ugly Underbelly is Good for Us" (Robin K. Hill).**

- Proofs show **why** something is true, not just that it is. Hill argues that teachers should present the full proof that SAT is NP-complete (Sipser's tableau construction, the four conjuncts and the legal windows).
- Its laborious detail shows the **nature of computability**: a Turing machine is only its finite sets and transitions, with "no interpretation" and "no summary", and the reduction to SAT has no shortcut.

## Cite this paper for

- **"All photos are fake until proven real"**: the argument for changing the default presumption about photographic content in the generative-AI era.
- **Content provenance (C2PA, cryptographic signing from the camera onwards) versus watermarking and AI-image detection** as responses to synthetic media.
- **The pedagogical case for teaching the full Cook-Levin proof** (Hill's half).

## Related papers (Carlos Baquero and co-authors)

- [Seeking Out Camille, and Being Open to Others]({{ '/papers/seeking-out-camille/' | relative_url }}). Communications of the ACM 2021, an earlier paired column with Robin K. Hill.
- [Is Having AI Generate Text Cheating?]({{ '/papers/is-having-ai-generate-text-cheating/' | relative_url }}). Communications of the ACM 2022, on AI-generated text and authenticity.
- [A Year Embedded in the Crypto-NFT Space]({{ '/papers/year-embedded-crypto-nft-space/' | relative_url }}). Communications of the ACM 2023, another column on digital authenticity and ownership.
