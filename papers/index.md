---
title: "Papers: summaries and open copies"
description: "Carlos Baquero — papers with plain-language summaries, citation data and freely shareable PDFs"
---

Each page below gives the full citation and DOI, the abstract, a plain-language summary, the concepts the paper is the right citation for, where the work is used in practice, BibTeX, and a PDF that can be shared freely (author preprint or accepted manuscript) or, where the publisher does not allow that, a link to an open copy elsewhere.

{% assign papers = site.pages | where: "layout", "paper" | sort: "year" | reverse %}
{% for p in papers %}
* [{{ p.title }}]({{ p.url | relative_url }}). {{ p.authors | join: ", " }}. *{{ p.venue }}*, {{ p.year }}.  
  {{ p.description }}
{% endfor %}

This catalogue is being extended to cover all my papers; more are added over time. Until it is complete, for a full list see [Google Scholar](https://scholar.google.com/citations?user=NAUDTpMAAAAJ&hl=en), [DBLP](https://dblp.org/pid/42/2941.html), [arXiv](https://arxiv.org/a/baquero_c_1) or [ORCID](https://orcid.org/0000-0002-3933-6850).

[← Home]({{ '/' | relative_url }})
