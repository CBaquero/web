---
layout: paper
title: "Encode Alone, Compose Together: Private Depth and the Composition Gap in Latent Multi-Agent Communication"
description: "Preprint (arXiv 2026) on how much LLM agents can encode their documents independently before a reader must process them jointly. Private depth L is the number of layers each of three workers computes alone before a frozen reader runs the rest over all documents together. On 730 HotpotQA bridge questions with Qwen3-4B (36 layers), computing the first eight layers privately recovers 84% of the accuracy lost with fully independent caches, and most of the benefit is gone by layer 16. Fully independent encoding costs 15 points on bridge questions, where one lookup determines the next, versus 5.25 on comparison questions. A composition gap appears: after twelve private layers the reader recalls every required fact on 479 of 544 problems yet gives 31 wrong totals, all fixed by reasoning over the same memory. With all 36 layers private, errors persist even with an 8,192-token reasoning budget. Recommendation: keep the private boundary at or below layer 8, and evaluate composition separately from retrieval."
authors: ["Luís Brito", "Carlos Baquero"]
venue: "arXiv:2612.13022 [cs.MA]"
venue_type: preprint
year: 2026
pub_date: "2026/12/08"
publisher: "arXiv"
report_number: "arXiv:2612.13022"
arxiv_id: "2612.13022"
doi: "10.48550/arXiv.2612.13022"
pdf: /pdf/brito2026-encode-alone-compose-together-arxiv-ccby.pdf
pdf_version: "Authors' preprint (arXiv v1, 8 December 2026), licensed CC BY 4.0."
other_versions:
  - label: "arXiv abstract page: arXiv:2612.13022"
    url: "https://arxiv.org/abs/2612.13022"
keywords: ["latent communication", "multi-agent systems", "LLM agents", "KV cache", "independent encoding", "private depth", "composition gap", "compositional reasoning", "multi-hop question answering", "HotpotQA", "Qwen3", "Llama"]
abstract: |
  When language-model agents encode documents independently, a reader can retrieve every fact it needs and still combine those facts incorrectly. We study this failure by varying how many layers three workers compute on their own before a reader processes their documents jointly. On 730 HotpotQA bridge questions, where one lookup determines the next, computing the first eight of Qwen3-4B's 36 layers independently recovers 84% of the accuracy lost with fully independent caches. The cost depends on the question: fully independent encoding lowers accuracy by 15 percentage points on a 300-question bridge subset and by 5.25 points on 400 questions that compare two independent lookups. Paired checkout and rounding problems let us test how the reader uses the facts it retrieves. After twelve private layers, it recalls every required fact stored by the workers on 479 of 544 problems, yet gives 31 wrong totals. Reasoning over the same memory corrects all 31. With all 36 layers private, 23 of 311 fully recalled problems still go wrong, even with an 8,192-token budget. On the bridge subset, that budget likewise leaves fully independent caches 9.7 percentage points behind a joint reading of the documents.
bibtex: |
  @misc{BritoB26encode,
    author        = {Lu{\'i}s Brito and Carlos Baquero},
    title         = {Encode Alone, Compose Together: Private Depth and the Composition Gap in Latent Multi-Agent Communication},
    year          = {2026},
    eprint        = {2612.13022},
    archivePrefix = {arXiv},
    primaryClass  = {cs.MA},
    doi           = {10.48550/arXiv.2612.13022}
  }
---

## Summary

When agents encode their documents **independently** and pass the KV caches to a reader, the reader can fail in two different ways. It can fail to **retrieve** a fact (an encoding-side failure), or it can retrieve every fact and still **combine them wrongly** (a read-side failure). A single accuracy score cannot tell these apart, so the paper separates them with two controls.

- **Private depth L.** Each of three workers runs the first L layers on its own document, which it encodes without seeing the question. A frozen reader then runs the remaining layers over all documents together.
  - L = 36 (all of Qwen3-4B's layers) is plain cache concatenation, and L = 0 is an ordinary joint reading of the text.
  - The paper relates this to systems that split a query from its documents (DeFormer, PreTTR, CEPE), but here the split is **between documents**.
- **Composition gap.** The second control holds the memory fixed and changes only how the reader uses it: repeat a stored fact, answer directly, or reason first. Among problems where the reader correctly repeats every stored fact, the composition gap is the share it still answers wrongly (after Press et al.'s compositionality gap).
- **Findings.**
  1. **The first layers can be private.** On 730 HotpotQA bridge questions, **depth 8 recovers 84%** of the gap between concatenated caches and joint text. Half of the benefit is gone by layers 10–14, and nearly all of it by layer 16.
  2. **The cost depends on how facts combine.** Fully independent encoding costs **15 points on bridge questions** (one lookup decides the next) versus **5.25 on comparison questions** (independent lookups). Learned cache repairs did not recover the loss on held-out tasks.
  3. **Recall is not composition.** On paired checkout and rounding problems with twelve private layers, the reader recalls every required fact on **479 of 544** problems yet gives **31 wrong totals**, and **reasoning over the same memory fixes all 31**.
  4. **Full isolation has a floor.** With all 36 layers private, **23 of 311** fully recalled problems still go wrong even with an **8,192-token** reasoning budget. On bridge questions, fully independent caches stay **9.7 points** behind joint reading.
- **Lessons.**
  - In Qwen3-4B, keep the private boundary **at or below layer 8 of 36**.
  - Evaluate whether readers can **use** the facts they retrieve, not just retrieve them: reasoning repairs composition only when some layers run jointly.
- **Limitations.**
  - The study uses three workers, two model families (Llama at one depth) and English inputs; the full depth sweep is on Qwen3-4B only.
  - Results vary with hardware backend (ROCm versus CUDA), and the arithmetic tasks are template-based.
  - The longer reasoning budget was a post-hoc sensitivity analysis.

## Cite this paper for

- **Private depth**: how many layers LLM agents can encode documents independently before joint processing (about 8 of 36 in Qwen3-4B), and how the cost depends on whether facts combine sequentially or independently.
- **The composition gap in latent multi-agent communication**: a reader can recall every stored fact and still compose them wrongly, which reasoning fixes only when some layers run jointly.
- **Separating retrieval from composition** when evaluating systems that pass KV-cache state between agents.

## Related papers (Carlos Baquero and co-authors)

- [Cache Merging as a Convergent Replicated State for Multi-Agent Latent Reasoning]({{ '/papers/cache-merging-convergent-latent-reasoning/' | relative_url }}). arXiv 2026, with Luís Brito, which found that merging caches transports latent traces but does not compose them beyond two agents; this paper studies that composition gap.
- [MaSRead: Content-Addressed Reading of Replicated Latent Stores]({{ '/papers/masread-replicated-latent-stores/' | relative_url }}). arXiv 2026, with Luís Brito and João Resende, on reading query-blind KV-cache fragments, where composition is likewise bounded by the frozen reader.
- [When Latent Agents Lie: KV-Cache Integrity in Multi-Agent LLM Collaboration]({{ '/papers/latent-agents-lie-kv-cache-integrity/' | relative_url }}). arXiv 2026, with Luís Brito, on the security of transported KV-cache state.
