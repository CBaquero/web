---
layout: paper
title: "Cache Merging as a Convergent Replicated State for Multi-Agent Latent Reasoning"
description: "Preprint (arXiv 2026) applying CRDT ideas to multi-agent latent reasoning in LLMs, where agents exchange KV-cache state instead of text. The usual operator, concatenating per-agent caches with RoPE re-encoding (named BagMerge), is non-commutative, and the best input order is unpredictable across settings, budgets, model scales and families. CanonicalMerge orders fragments by content (mean K-norm at a middle layer), so the merged cache is byte-identical under any input permutation (checked bit-for-bit on Qwen3-1.7B and 4B). The durable state is a set of content-addressed latent fragments merged by union (a state-based CvRDT), with CanonicalMerge as its deterministic render, so it is commutative, associative, idempotent and absorbs duplicates. CanonicalMerge matches the best BagMerge ordering without knowing it, including on Llama-3.1-8B where the ordering gap reaches 19 points. It is the best cache-level method on HotpotQA and MuSiQue, while output-level fusion (PackLLM) trails by 45 points. With more than two agents, merging transports latent traces but does not compose them."
authors: ["Carlos Baquero", "Luís Brito"]
venue: "arXiv:2607.01308 [cs.MA]"
venue_type: preprint
year: 2026
pub_date: "2026/07/01"
publisher: "arXiv"
report_number: "arXiv:2607.01308"
arxiv_id: "2607.01308"
doi: "10.48550/arXiv.2607.01308"
pdf: /pdf/baquero2026-cache-merging-convergent-latent-reasoning-arxiv-v2.pdf
pdf_version: "Authors' preprint (arXiv v2, 2 October 2026). Version 2 adds a cross-family evaluation (Llama-3.1-8B), ordering-policy and zero-latent-step controls, a matched-budget text baseline, a larger natural-language evaluation (HotpotQA n=200, MuSiQue 2-hop) and an attention-mass analysis. It also corrects v1's HotpotQA reading: the parity seen at n=50 does not hold at n=200."
other_versions:
  - label: "arXiv abstract page: arXiv:2607.01308"
    url: "https://arxiv.org/abs/2607.01308"
  - label: "arXiv v1 (1 July 2026)"
    url: "https://arxiv.org/abs/2607.01308v1"
keywords: ["multi-agent systems", "latent reasoning", "LLM agents", "KV cache", "cache merging", "RoPE", "CRDT", "CvRDT", "convergent replicated state", "content addressing", "commutativity", "idempotence", "federated inference", "LatentMAS", "HotpotQA", "MuSiQue"]
abstract: |
  Multi-agent latent reasoning composes the KV-cache contributions of several agents into one context for a final agent. Prior work (Agent Primitives) does this by concatenating per-agent caches with RoPE re-encoding, a construction we name BagMerge. BagMerge is non-commutative, and the best input ordering is not predictable a priori: it shifts with deployment regime, latent-step budget, model scale, and model family. We make this cache exchange a convergent replicated state. CanonicalMerge fixes the layout by a content-determined ordering (mean K-norm at a middle layer), making the merged cache byte-identical under any input permutation, verified on synthetic tensors (N ≤ 5) and bit-for-bit on real Qwen3-1.7B and Qwen3-4B KV state. We then separate state from layout: the durable object is a set of content-addressed latent fragments merged by set union, a state-based CvRDT, and CanonicalMerge is its deterministic render, so every accuracy number is inherited and re-delivered duplicates are absorbed. On a partitioned-reasoning benchmark CanonicalMerge matches the best BagMerge ordering without knowing which it is (within 4 points in all 12 cells at 1.7B; same picture at 4B), and on Llama-3.1-8B, where the ordering gap grows to 19 points, it again tracks the best ordering. On HotpotQA (n = 200) and MuSiQue it is the best cache-level method, at a 7-point F1 cost against shipping the text on HotpotQA and at parity on MuSiQue, while the output-fusion baseline PackLLM trails by 45 points. At k > 2 we delimit the approach: cache merge transports latent traces but does not by itself compose them.
bibtex: |
  @misc{BaqueroB26cachemerge,
    author        = {Carlos Baquero and Lu{\'i}s Brito},
    title         = {Cache Merging as a Convergent Replicated State for Multi-Agent Latent Reasoning},
    year          = {2026},
    eprint        = {2607.01308},
    archivePrefix = {arXiv},
    primaryClass  = {cs.MA},
    doi           = {10.48550/arXiv.2607.01308}
  }
---

## Summary

In **multi-agent latent reasoning** (e.g. LatentMAS), LLM agents pass **KV-cache state** instead of text, and a final agent attends over the combined caches. This paper argues that the operator combining those caches was left implicit, is flawed, and should be treated as a **convergent replicated state**, in the sense of CRDTs.

- **The flaw: BagMerge.** The de facto operator (from Agent Primitives) concatenates agents' caches along the sequence axis and re-encodes positions with **RoPE**.
  - It is **non-commutative**: which agent's fragment occupies the privileged position-0 prefix changes the answer.
  - The best ordering shifts with deployment regime, latent-step budget, model scale and model family, so no safe order can be fixed in advance.
  - In federated or query-blind inference, where independent parties contribute pre-encoded state without a coordinator, order independence is essential.
- **CanonicalMerge.** Fragments are laid out by a **content-determined order** (mean K-norm at a middle layer), not by caller order. The merged cache is **byte-identical under any permutation**: verified algorithmically for up to five agents and bit-for-bit on real Qwen3-1.7B and 4B KV state.
- **State versus layout.**
  - The durable object is **LatentFragmentSet**, a set of **content-addressed latent fragments** merged by **set union**: a **state-based CvRDT** that is commutative, associative and idempotent, and absorbs re-delivered duplicates.
  - CanonicalMerge is its deterministic **render** at decode time, so all accuracy results carry over exactly.
  - (The render on its own is not idempotent; the algebraic guarantees hold on the state.)
- **Evaluation.**
  - On a partitioned-reasoning benchmark that puts the merge on the critical path (multi-seed, Holm-corrected), CanonicalMerge **matches the best fixed ordering in each regime without choosing it**: within 4 points in all 12 cells at 1.7B, with the same picture at 4B.
  - On Llama-3.1-8B, where the ordering gap grows to 19 points, it again tracks the best ordering.
  - On **HotpotQA** (n = 200) and **MuSiQue** 2-hop, it is the best cache-level method: 7 F1 points behind sending the text on HotpotQA, and at parity on MuSiQue.
  - Output-level fusion (**PackLLM**) trails by **45 points** at matched budget.
  - Under repeated fragment re-delivery, accuracy and cache size stay flat, while a provenance-free operator degrades and grows linearly.
- **Limits.**
  - With more than two agents, cache merging **transports** latent traces but does not **compose** them, which motivates follow-up work.
  - Convergence is syntactic: byte-identical duplicates are absorbed, but semantic near-duplicates are not.
  - Rendering is lazy, an O(m) re-render per decode.
  - The benchmarks are mostly synthetic.

## Cite this paper for

- **The non-commutativity of concat-with-RoPE KV-cache merging (BagMerge)** and the unpredictability of the best agent ordering in multi-agent latent reasoning.
- **Treating inter-agent KV-cache exchange as a CRDT**: content-addressed latent fragments merged by set union, with a deterministic, permutation-invariant render (CanonicalMerge).
- **Order-independent, duplicate-absorbing latent state** as a basis for federated or query-blind multi-agent LLM inference without a coordinator.

## Related papers (Carlos Baquero and co-authors)

- [Encode Alone, Compose Together: Private Depth and the Composition Gap in Latent Multi-Agent Communication]({{ '/papers/encode-alone-compose-together/' | relative_url }}). arXiv 2026, with Luís Brito, on how many layers agents can encode independently and why a reader can recall every fact yet compose them wrongly.
- [MaSRead: Content-Addressed Reading of Replicated Latent Stores]({{ '/papers/masread-replicated-latent-stores/' | relative_url }}). arXiv 2026, with Luís Brito and João Resende, on reading a CRDT-merged store of KV-cache fragments by content, with hard-masked decoding.
- [When Latent Agents Lie: KV-Cache Integrity in Multi-Agent LLM Collaboration]({{ '/papers/latent-agents-lie-kv-cache-integrity/' | relative_url }}). arXiv 2026, with Luís Brito, on the security of transported KV-cache state when an agent is malicious, and authenticating it with an HMAC manifest.
- [Conflict-Free Replicated Data Types]({{ '/papers/conflict-free-replicated-data-types/' | relative_url }}). SSS 2011, which defines the state-based CvRDTs (join-semilattice states merged by join) that this paper applies to KV-cache state.
- [Delta State Replicated Data Types]({{ '/papers/delta-state-crdts/' | relative_url }}). Journal of Parallel and Distributed Computing 2018, on state-based CRDTs whose merge, like the fragment-set union here, is idempotent and tolerates duplicate delivery.
- [Conflict-Free Replicated Data Types (CRDTs)]({{ '/papers/crdts-encyclopedia-entry/' | relative_url }}). Encyclopedia of Big Data Technologies 2019, a concise overview of CRDTs.
