---
layout: paper
title: "When Science Goes Agentic"
description: "A Communications of the ACM column (2026) arguing that research is moving from 'vibe science' (a human drives, with AI as a fast collaborator) to agentic science (AI runs experiment loops with humans gating goals), and eventually to autonomous science. Examples include Knuth's open problem solved by Claude Opus 4.6 and an AI-written finance paper. The column argues that peer review will be overwhelmed and that agentic workflows naturally record dead ends. It proposes the experiment bundle (data, prompts, agent configurations, environment, evaluation and a dead-end log) as a first-class publication artifact, and calls for an agentic science hub to share, fork and audit such bundles."
authors: ["Carlos Baquero"]
venue: "Communications of the ACM"
venue_type: journal
volume: 69
issue: 7
firstpage: 10
lastpage: 12
year: 2026
pub_date: "2026/07"
publisher: "ACM"
doi: "10.1145/3807960"
pdf: /pdf/baquero2026-when-science-goes-agentic-cacm-authorversion.pdf
pdf_version: "Author's version (March 2026), with ACM's author-version notice. The print column is an edited version."
keywords: ["agentic science", "vibe science", "AI for science", "AI agents", "Claude Code", "vibe coding", "peer review", "reproducibility", "negative results", "experiment bundles", "research infrastructure", "scientific publishing"]
abstract_heading: "Overview (the column has no abstract; written for this page)"
abstract: |
  As code generation becomes nearly free, the bottlenecks in research move to conjectures, review and the platforms for sharing work. This column describes a spectrum from vibe science through agentic science to autonomous science, with recent examples of AI agents doing real research. It argues that peer review will not keep up with agentic output. It proposes publishing experiment bundles, including the log of dead ends that agentic workflows naturally keep, and calls for a dedicated platform where such research can be shared, forked, replayed and audited.
bibtex: |
  @article{Baquero26agentic,
    author    = {Carlos Baquero},
    title     = {When Science Goes Agentic},
    journal   = {Communications of the ACM},
    volume    = {69},
    number    = {7},
    pages     = {10--12},
    year      = {2026},
    doi       = {10.1145/3807960}
  }
---

## Summary

Following the author's earlier BLOG@CACM post on programming, "The Last Solo Programmers" (April 2025), this column argues that the wave that turned **vibe coding** into a transition is now reaching **science itself**. Soon AI-generated code will be inspected about as rarely as compiler output, outside high-stakes and adversarial settings, and co-generated formal attestations can help. If producing code and running computational experiments becomes nearly free, the bottlenecks move to **conjectures, review and sharing platforms**.

- **Vibe science.** A researcher converses with an AI agent that fits models, tests properties and proposes new approaches.
  - Donald Knuth's March 2026 note reports an open problem he had worked on for weeks being **solved by Claude Opus 4.6**.
  - Vincent Grégoire produced a complete finance paper in four days, with Claude Code drafting overnight and several AI tools acting as reviewers.
  - The author ran a similar, smaller experiment, "The Patterns of Research Excellence".
- **A spectrum.**
  1. **Vibe science**: a human drives, and the model is a fast collaborator.
  2. **Agentic science**: the system runs experiment loops, and humans gate objectives and stopping conditions.
  3. **Autonomous science**: the system chooses problems and spreads effort across them, escalating to humans for audits and direction.

  We are crossing from the first stage to the second. The key is chaining capabilities into end-to-end workflows.
- **The review bottleneck.**
  - Peer review was already strained by misaligned incentives in for-profit publishing.
  - AAAI-26 added AI-generated reviews and discussion summaries, and ICLR experimented with AI-assisted reviewing. The consensus is that AI should supplement human review, not replace it.
  - That consensus assumes stable submission volumes, which agentic output will break. How authors disclose AI use is also unclear.
- **The dead-end archive.**
  - Science rarely reports negative results, but agentic workflows **record dead ends as a by-product**, in memory and markdown files.
  - The proposed unit of publication is the **experiment bundle**: data pointers and preprocessing, exact prompts and agent configurations, environment, seeds, evaluation script, and a **dead-end log**.
  - Review then becomes replaying, spot-checking and auditing bundles, eventually by agents.
- **The missing platform.** There is no purpose-built, versioned and commentable hub for agentic research. GitHub, community repositories of skills and workflows, and AIxiv are early approximations. Such a hub would offer forking, structured methods and dead-end metadata, and generative review pipelines.
- **Closing.** Like earlier waves of automation, this will reshape science without ending it. The question is whether we build the **infrastructure** to keep it rigorous, transparent and cumulative: "The tools are moving faster than the institutions."

## Cite this paper for

- **A vibe, agentic and autonomous spectrum for AI-driven science**, and the claim that research is crossing into the agentic stage.
- **Experiment bundles and dead-end logs as first-class research artifacts**, giving negative results a natural publication channel.
- **The coming peer-review bottleneck** and the call for shared infrastructure (an agentic science hub) for reproducible, cumulative AI-driven research.

## Related papers (Carlos Baquero and co-authors)

- [Is Having AI Generate Text Cheating?]({{ '/papers/is-having-ai-generate-text-cheating/' | relative_url }}). Communications of the ACM 2022, the author's earlier column on co-writing with GPT-3.
- [Picking Publication Targets]({{ '/papers/picking-publication-targets/' | relative_url }}). Communications of the ACM 2022, on the publishing and peer-review system this column expects agentic science to strain.
