---
layout: paper
title: "MaSRead: Content-Addressed Reading of Replicated Latent Stores"
description: "Preprint (arXiv 2026) on reading a CRDT-merged store of LLM key-value cache fragments, which independent agents produce without knowing the query that will later read them. Decoding over the whole merged cache fails because colocated fragments interfere ('colocation is not addressability'), and it gets worse as the store grows. MaSRead (masked signature read) routes to fragments through opaque keyed tag sets derived from their words, decodes each selected fragment under a hard attention mask that hides the rest, and walks a signature graph to reach the fragments a multi-hop query needs. It works across chain, pipeline, symmetric, hub and natural-language stores (MuSiQue, HotpotQA), stays effective as unrelated fragments accumulate, and transfers from Qwen3 to Llama. Decoding cost after routing depends on fragment length, not store size. Lexical routing can miss evidence with no shared words, and answer composition is bounded by the frozen reader. A reproducibility artifact is on Zenodo."
authors: ["Carlos Baquero", "Luís Brito", "João Resende"]
venue: "arXiv:2608.11218 [cs.AI]"
venue_type: preprint
year: 2026
pub_date: "2026/07/21"
publisher: "arXiv"
report_number: "arXiv:2608.11218"
arxiv_id: "2608.11218"
doi: "10.48550/arXiv.2608.11218"
pdf: /pdf/baquero2026-masread-replicated-latent-stores-arxiv-ccby.pdf
pdf_version: "Authors' preprint (arXiv v1, 21 July 2026), licensed CC BY 4.0."
other_versions:
  - label: "arXiv abstract page: arXiv:2608.11218"
    url: "https://arxiv.org/abs/2608.11218"
keywords: ["latent communication", "multi-agent systems", "LLM agents", "KV cache", "key-value caches", "content addressing", "CRDT", "replicated store", "attention masking", "multi-hop question answering", "query-blind encoding", "MuSiQue", "HotpotQA", "LatentMAS"]
abstract: |
  Independent agents that reason in latent space can share computed state as key-value cache fragments rather than text. Merged by a conflict-free replicated data type, these fragments form a store that converges under any delivery order or duplication. Yet a later query, unknown at encode time, cannot reliably read the merged cache: colocated fragments interfere, so colocation is not addressability. MaSRead addresses the read to content. It routes through opaque keyed tag sets derived from fragment words and decodes each selected fragment under a hard attention mask that hides the rest. Under lexical connectivity, a graph walk reaches the fragments required by a multi-hop query. Across chain, pipeline, symmetric, hub, and natural-language stores, MaSRead recovers visited fragments in isolation, remains effective as unrelated fragments accumulate, and transfers to another model family. After routing, materialized decoding depends on fragment length rather than total store size; end-to-end work still includes store-dependent routing and one read per visited fragment. The limits are explicit: lexical routing can miss disconnected evidence, and answer composition remains bounded by the frozen reader. Thus a replicated latent store becomes selectively readable for later queries when the needed fragments connect to the query through content.
bibtex: |
  @misc{BaqueroBR26masread,
    author        = {Carlos Baquero and Lu{\'i}s Brito and Jo{\~a}o Resende},
    title         = {{MaSRead}: Content-Addressed Reading of Replicated Latent Stores},
    year          = {2026},
    eprint        = {2608.11218},
    archivePrefix = {arXiv},
    primaryClass  = {cs.AI},
    doi           = {10.48550/arXiv.2608.11218}
  }
---

## Summary

Agents that reason in latent space can share **KV-cache fragments** instead of text. Merged by a **CRDT** (set union), the fragments form a **replicated latent store** that converges under any delivery order or duplication. This paper asks the next question: can a **later query, unknown when the fragments were encoded**, actually read that store?

- **Diagnosis: colocation is not addressability.** Decoding over the whole merged cache fails, because colocated fragments interfere, and it gets worse as the store grows.
  - In a mechanism test on Qwen3-1.7B, reading the colocated pair scores 0.625, and masking to the target fragment restores **1.000**.
  - A deliberately wrong mask returns the *other* fragment's value (0.000 correct). The mask acts as an **address**; the missing operation is addressing, not denoising.
- **MaSRead (masked signature read).**
  1. **Route by content**: each fragment carries an opaque, keyed set of tags derived from its words, and the query is matched against them.
  2. **Read in isolation**: decode each selected fragment under a **hard attention mask** that hides the rest of the store.
  3. **Walk**: follow a signature graph to collect the several fragments a **multi-hop** query needs.
- **Evaluation.** Fragments are encoded query-blind.
  - **Store structures:** synthetic chain, pipeline, symmetric and hub stores, plus real multi-hop text (MuSiQue 2-hop and HotpotQA bridge, using supporting paragraphs as fragments, with topical distractors added).
  - **Robustness and transfer:** MaSRead recovers the visited fragments in isolation and stays effective as unrelated fragments accumulate. It works across Qwen3 at three scales and **transfers to Llama**.
  - **Cost:** after routing, decoding cost depends on **fragment length, not total store size**, though routing still scales with the store and each visited fragment costs one read.
- **Limits.**
  - **Routing is lexical**: a needed fragment that shares no words with the query or its neighbours is never reached. A constructed counterexample family shows this, and coverage on real text is below one.
  - Answer **composition** is bounded by the frozen reader model.
  - The read is not compared against text retrieval, which presumes the source text is kept.

## Cite this paper for

- **"Colocation is not addressability"**: a CRDT-merged store of query-blind KV-cache fragments cannot be read by decoding over the whole cache.
- **Content-addressed, hard-masked reading of latent stores**: keyed lexical signatures, isolated decoding of each fragment, and a graph walk for multi-hop queries.
- **Read cost independent of store size after routing**, making replicated latent memory selectively readable by later, unforeseen queries.

## Implementations

- [MaSRead: Reproducibility Artifact](https://doi.org/10.5281/zenodo.21459414) (Zenodo, v1.0.0, Apache-2.0). It contains the modified LatentMAS implementation, experiment and diagnostic scripts, model-free protocol tests, the frozen results behind the paper's tables and figures, and CPU-only verification tools.

## Related papers (Carlos Baquero and co-authors)

- [Encode Alone, Compose Together: Private Depth and the Composition Gap in Latent Multi-Agent Communication]({{ '/papers/encode-alone-compose-together/' | relative_url }}). arXiv 2026, with Luís Brito, on how many layers agents can encode independently and why a reader can recall every fact yet compose them wrongly.
- [Cache Merging as a Convergent Replicated State for Multi-Agent Latent Reasoning]({{ '/papers/cache-merging-convergent-latent-reasoning/' | relative_url }}). arXiv 2026, with Luís Brito, which introduces the content-addressed fragment set (a state-based CvRDT) whose read this paper addresses.
- [When Latent Agents Lie: KV-Cache Integrity in Multi-Agent LLM Collaboration]({{ '/papers/latent-agents-lie-kv-cache-integrity/' | relative_url }}). arXiv 2026, with Luís Brito, on the integrity of transported KV-cache state.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011, the CRDT foundations behind the convergent latent store.
