---
layout: paper
title: "The Dynamics of Remembering and Forgetting"
description: "A Communications of the ACM column (from the BLOG@CACM post 'Biases in Author Recognition', 2022) on how readers assign credit to a paper's authors. Memory and attention are selective, and author order is ambiguous (alphabetical or by contribution). Citations follow preferential attachment, with many papers never cited and classics eventually uncited. The Matthew effect gives famous co-authors most of the credit, and early wins compound, as a study of research funding shows. Hidden figures such as Harriet Zuckerman, whose work underlay Merton's Matthew effect, illustrate the Matilda effect. The column backs contribution statements and blind review, and recalls 'Camille Noûs' as a symbol of collective, unseen contributors."
authors: ["Carlos Baquero", "Rosa Cabecinhas"]
venue: "Communications of the ACM"
venue_type: journal
volume: 65
issue: 7
firstpage: 12
lastpage: 13
year: 2022
pub_date: "2022/07"
publisher: "ACM"
doi: "10.1145/3535190"
pdf: /pdf/baquero2022-remembering-forgetting-cacm-authorversion.pdf
pdf_version: "Authors' version (March 2022, the BLOG@CACM post \"Biases in Author Recognition\"), converted to PDF from the authors' Word file, with ACM's author-version notice. The print column is an excerpt."
other_versions:
  - label: "Copy in the INESC TEC repository (handle 123456789/13451)"
    url: "https://repositorio.inesctec.pt/handle/123456789/13451"
  - label: "Copy in RepositóriUM (University of Minho), hdl 1822/78498"
    url: "https://hdl.handle.net/1822/78498"
keywords: ["author recognition", "scientific credit", "Matthew effect", "Matilda effect", "preferential attachment", "citations", "author order", "contribution statements", "blind review", "research funding", "sociology of science", "memory and bias"]
abstract_heading: "Overview (the column has no abstract; written for this page)"
abstract: |
  When we read a paper, whom do we credit? Starting from the selectivity of human memory and attention, this column looks at the biases in author recognition. These include ambiguous author-order conventions, preferential attachment in citations, the Matthew effect, which favours already famous authors and early winners, and the hidden figures it erases (the Matilda effect). It discusses remedies such as contribution statements and blind review.
bibtex: |
  @article{BaqueroC22,
    author    = {Carlos Baquero and Rosa Cabecinhas},
    title     = {The dynamics of remembering and forgetting},
    journal   = {Communications of the ACM},
    volume    = {65},
    number    = {7},
    pages     = {12--13},
    year      = {2022},
    doi       = {10.1145/3535190}
  }
---

## Summary

Written by a computer scientist and a social psychologist, and first posted on BLOG@CACM (1 April 2022) as "Biases in Author Recognition", this column examines **how credit for scientific work is remembered and distributed**.

- **Selective memory.** Memory is reconstruction shaped by context, and attention is an economy in which much goes unnoticed (selective-attention experiments). Readers therefore simplify when judging who did what in a paper.
- **Author order.** A paper by Alice, Bob and Eve can be read as **alphabetical** (equal shares) or as **contribution order** (Alice led, Eve was senior and perhaps funded it). Mathematics mostly uses alphabetical order, while computer science has no clear convention. **Author contribution statements**, required by some journals, remove the ambiguity but are rare in computer science.
- **Preferential attachment.** As in Barabási and Albert's model of the Web, papers that are already cited attract more citations.
  - Up to **20%** of Engineering and Technology papers stay uncited after ten years.
  - Citations decay as ideas move into reviews, and very well-known concepts stop being cited at all (RAID and Patterson, Gibson and Katz): "both a tragedy and a compliment".
- **The Matthew effect** (Merton). Within a single paper, a famous co-author gets most of the credit, and well-known names make new work more visible.
  - Nobel laureates report that their name on a paper can overshadow younger co-authors, who later benefit retroactively.
  - Recognition of authors and institutions helps work spread, which is a justification for **blind review**. Blind review is not standard in grant applications.
- **Early birds.** Bol, de Vaan and van de Rijt (2018) found that researchers who narrowly won an early grant went on to secure about twice as much funding over the next eight years as comparable applicants who narrowly missed. Early success compounds, and early rejection can discourage applying again: learn to cope with failure and keep trying.
- **Hidden figures.** Merton's Matthew-effect work relied heavily on **Harriet Zuckerman's** research, which he later acknowledged; Rossiter named the erasure of women's contributions the **Matilda effect**. The pseudonymous co-author **Camille Noûs** symbolizes the many collective, unseen contributors, although, by the Matthew effect, readers might one day remember only Camille.

## Cite this paper for

- **Biases in how readers attribute credit among co-authors**: author-order conventions, fame and the Matthew effect.
- **Preferential attachment and decay in citations**, including uncited papers and classics that stop being cited.
- **The case for contribution statements and blind review**, and awareness of hidden contributors (the Matilda effect).

## Related papers (Carlos Baquero and co-authors)

- [Seeking Out Camille, and Being Open to Others]({{ '/papers/seeking-out-camille/' | relative_url }}). Communications of the ACM 2021, with Robin K. Hill, including the post "We Are Camille" on the collective author Camille Noûs.
- [Picking Publication Targets]({{ '/papers/picking-publication-targets/' | relative_url }}). Communications of the ACM 2022, another column on how science is published and recognized.
- [Is Having AI Generate Text Cheating?]({{ '/papers/is-having-ai-generate-text-cheating/' | relative_url }}). Communications of the ACM 2022, which also discusses authorship credit, here for AI-generated text.
