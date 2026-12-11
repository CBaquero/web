---
layout: paper
title: "When Latent Agents Lie: KV-Cache Integrity in Multi-Agent LLM Collaboration"
description: "Preprint (arXiv 2026) auditing the security of multi-agent LLM collaboration in which specialists send a short visible commitment but also pass their full KV-cache state to a coordinator. In clean split-evidence question answering, latent collaboration beats matched text collaboration (Qwen3-4B on transformed HiddenBench: EM/F1 0.338/0.486 versus 0.231/0.369, with the same direction on Qwen3-8B and HotPotQA). A malicious specialist can steer answers with false commitments, but tampering with the hidden KV state can collapse performance while the visible commitment still looks plausible. Text-only verifiers miss this, and magnitude-based quarantine stops naive attacks but not adaptive norm-matched ones. The reliable fix is transport integrity: an HMAC-SHA256 manifest binding specialist, session, model, commitment, tensor metadata and payload digest. It accepted all 774 honest replayed payloads and rejected all 295 tampered ones."
authors: ["Luís Brito", "Carlos Baquero"]
venue: "arXiv:2606.28958 [cs.MA]"
venue_type: preprint
year: 2026
pub_date: "2026/06/27"
publisher: "arXiv"
report_number: "arXiv:2606.28958"
arxiv_id: "2606.28958"
doi: "10.48550/arXiv.2606.28958"
pdf: /pdf/brito2026-latent-agents-lie-kv-cache-integrity-arxiv-ccby.pdf
pdf_version: "Authors' preprint (arXiv v1, 27 June 2026), licensed CC BY 4.0."
other_versions:
  - label: "arXiv abstract page: arXiv:2606.28958"
    url: "https://arxiv.org/abs/2606.28958"
keywords: ["multi-agent systems", "LLM agents", "latent communication", "KV cache", "AI security", "integrity", "adversarial attacks", "malicious agents", "hidden-state manipulation", "HMAC", "message authentication", "transport security", "HiddenBench", "HotPotQA", "Qwen3"]
abstract: |
  LLM agents can share more than text. In some systems, an agent can send a short visible message while also passing its full KV-cache state to another model. This hidden state can help the final model combine evidence from several agents, but it is also hard to inspect. A visible message may look harmless even if the hidden state has been changed. We study this problem in a multi-agent question-answering setup. Specialists each see part of the evidence, send a short commitment, and pass full KV-cache state to a coordinator. In clean runs, this latent collaboration improves over a matched text-only version. On transformed HiddenBench with Qwen3-4B, it reaches EM/F1 of 0.338/0.486, compared with 0.231/0.369 for text collaboration. Qwen3-8B and HotPotQA runs show the same direction of improvement. The problem appears when one specialist is malicious. Some false visible commitments can steer answers. More seriously, changing the hidden KV state can collapse performance even when the visible commitment still looks plausible. A verifier that checks only text misses this failure mode. Simple magnitude checks catch some obvious corruptions, but adaptive attacks can evade them while still damaging the final answer. The most reliable fix we find is not to guess whether hidden state looks normal, but to protect it in transport. We implement an HMAC-SHA256 manifest that binds the specialist, session, model, visible commitment, tensor metadata, and payload digest. It accepts all 774 honest replayed payloads and rejects all 295 recorded tampered payloads. The main lesson is that full-KV latent memory can be useful, but it should be treated as a security-sensitive object, not as ordinary internal model state.
bibtex: |
  @misc{BritoB26latentlie,
    author        = {Lu{\'i}s Brito and Carlos Baquero},
    title         = {When Latent Agents Lie: {KV}-Cache Integrity in Multi-Agent {LLM} Collaboration},
    year          = {2026},
    eprint        = {2606.28958},
    archivePrefix = {arXiv},
    primaryClass  = {cs.MA},
    doi           = {10.48550/arXiv.2606.28958}
  }
---

## Summary

In **latent collaboration**, a specialist agent sends a short visible commitment to a coordinator, together with its **full KV-cache state**. The hidden state can carry far more evidence than text, but it is **opaque to inspection**. This paper asks what happens when one specialist is compromised.

- **Setting.** Split-evidence question answering: each specialist sees part of the evidence, commits in text and hands over its KV state, and a coordinator answers. The main experiments use Qwen3-4B on a transformed **HiddenBench**, with checks on Qwen3-8B and **HotPotQA**.
- **The benefit.** With no attacker, latent collaboration beats a matched text-only version: **EM/F1 0.338/0.486 versus 0.231/0.369**. The paper notes that the exact-match interval still crosses zero, so the support is stronger for F1.
- **Threat model.** An attacker controls one specialist, in tiers:
  - **Tier A:** only its visible text;
  - **Tier B:** write access to its hidden KV state, without gradients (random corruption, high-magnitude scaling, sign flips, norm-matched substitution, transfer attacks);
  - **Tier C:** Tier B plus white-box gradient access through the coordinator, as an adaptive upper bound.

  Benchmarks, answer keys, honest specialists and coordinator code are untouched.
- **The failures.**
  - False commitments can **steer** answers.
  - **Hidden-state tampering is the more reproducible failure**: random corruption or 8× scaling collapses latent performance to near zero while the visible commitment still looks plausible.
  - Influence-map diagnostics show that steering can be causally mediated by the malicious specialist's KV memory.
- **Defences that fall short.**
  - A **text-only verifier** misses hidden corruption, and often rejects useful honest evidence.
  - **Magnitude quarantine** stops the naive attacks, but **adaptive norm-matched attacks evade it**: HiddenBench EM/F1 falls from 0.323/0.471 to 0.077/0.119, and on HotPotQA none of 100 malicious states is rejected.
  - A learned sanitizer does no better than randomly dropping the same budget of states.
- **The fix: transport integrity.** Rather than guess whether hidden state "looks normal", authenticate it. An **HMAC-SHA256 manifest** binds specialist identity, session, model, visible commitment, tensor metadata and payload digest. It **accepted 774/774 honest replayed payloads and rejected 295/295 tampered ones**.
  - This protects against substitution in transit. It does not cover a compromised endpoint or a specialist that lies semantically.
- **Lesson.** Full-KV latent memory is useful, but it is a **security-sensitive object**, not ordinary internal model state.

## Cite this paper for

- **The KV-cache integrity problem in latent multi-agent LLM collaboration**: hidden-state tampering can collapse answers while visible messages look plausible.
- **Evidence that text-only verification and magnitude-based anomaly filters are insufficient** against adaptive latent attacks.
- **Authenticated transport of KV state** (an HMAC manifest binding identity, session, model, commitment and payload digest) as a practical integrity boundary.

## Related papers (Carlos Baquero and co-authors)

- [Encode Alone, Compose Together: Private Depth and the Composition Gap in Latent Multi-Agent Communication]({{ '/papers/encode-alone-compose-together/' | relative_url }}). arXiv 2026, with Luís Brito, on how many layers agents can encode independently and why a reader can recall every fact yet compose them wrongly.
- [MaSRead: Content-Addressed Reading of Replicated Latent Stores]({{ '/papers/masread-replicated-latent-stores/' | relative_url }}). arXiv 2026, with Luís Brito and João Resende, on reading a CRDT-merged store of KV-cache fragments by content, with hard-masked decoding.
- [Cache Merging as a Convergent Replicated State for Multi-Agent Latent Reasoning]({{ '/papers/cache-merging-convergent-latent-reasoning/' | relative_url }}). arXiv 2026, with Luís Brito, on how to merge agents' KV-cache state in an order-independent, convergent way.
- [Bounding Byzantine Impact in Open CRDT Systems]({{ '/papers/bounding-byzantine-impact-open-crdt-systems/' | relative_url }}). PaPoC 2026, on limiting the damage malicious participants can do to shared replicated state.
