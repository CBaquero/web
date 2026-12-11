---
layout: paper
title: "Link Community Detection Using Generative Model and Nonnegative Matrix Factorization"
description: "A generative model of link (edge) communities in networks, extending Ball et al.'s model with per-community size parameters, fitted by nonnegative matrix factorization (NMF). An iterative bipartition extension (NMFIB) finds the number of communities automatically and runs faster. NMFIB has the best minimum description length on 13 of 16 real networks against Ball et al.'s and Ahn et al.'s methods. It also does well on a synthetic link-community benchmark and finds communities enriched in Gene Ontology terms in a yeast protein-protein interaction network."
authors: ["Dongxiao He", "Di Jin", "Carlos Baquero", "Dayou Liu"]
venue: "PLoS ONE"
venue_type: journal
volume: 9
issue: 1
year: 2014
pub_date: "2014/01/28"
publisher: "Public Library of Science"
doi: "10.1371/journal.pone.0086899"
pdf: /pdf/he2014-link-community-detection-nmf-plosone-published-ccby.pdf
pdf_version: "Published version (open access under the Creative Commons Attribution License). In the journal it is article e86899."
keywords: ["community detection", "link communities", "overlapping communities", "complex networks", "generative models", "nonnegative matrix factorization", "iterative bipartition", "minimum description length", "protein-protein interaction networks"]
abstract: |
  Discovery of communities in complex networks is a fundamental data analysis problem with applications in various domains. While most of the existing approaches have focused on discovering communities of nodes, recent studies have shown the advantages and uses of link community discovery in networks. Generative models provide a promising class of techniques for the identification of modular structures in networks, but most generative models mainly focus on the detection of node communities rather than link communities. In this work, we propose a generative model, which is based on the importance of each node when forming links in each community, to describe the structure of link communities. We proceed to fit the model parameters by taking it as an optimization problem, and solve it using nonnegative matrix factorization. Thereafter, in order to automatically determine the number of communities, we extend the above method by introducing a strategy of iterative bipartition. This extended method not only finds the number of communities all by itself, but also obtains high efficiency, and thus it is more suitable to deal with large and unexplored real networks. We test this approach on both synthetic benchmarks and real-world networks including an application on a large biological network, and compare it with two highly related methods. Results demonstrate the superior performance of our approach over competing methods for the detection of link communities.
bibtex: |
  @article{HeJBL14,
    author    = {Dongxiao He and Di Jin and Carlos Baquero and Dayou Liu},
    title     = {Link Community Detection Using Generative Model and Nonnegative Matrix Factorization},
    journal   = {PLoS ONE},
    volume    = {9},
    number    = {1},
    pages     = {e86899},
    year      = {2014},
    doi       = {10.1371/journal.pone.0086899}
  }
---

## Summary

Most community detection groups the **nodes** of a network. Grouping the **links** instead lets a node belong naturally to several communities, one for each kind of relationship it takes part in. Generative models are a principled way to find modular structure, but almost all of them target node communities. This paper gives a generative model for **link communities** and an efficient way to fit it.

- **The model.** Each link belongs to one of c communities, with soft membership. A link (i, j) in community z is generated according to how important nodes i and j are in z. The model builds on **Ball et al.'s model** and adds a parameter per community for its size, which makes it more flexible.
- **Fitting by NMF.** Fitting the model is cast as minimizing the squared loss between the adjacency matrix A and XXᵀ, with X ≥ 0 under constraints. The constraints are relaxed into a penalty term, giving multiplicative update rules for **nonnegative matrix factorization**.
- **Choosing the number of communities.** The **NMFIB** extension repeatedly bipartitions communities, using **partition density** to decide when to stop. It needs no preset c and is much faster than the original method.
- **Evaluation.**
  - Compared with **Ball et al.'s generative method** and **Ahn et al.'s link communities**.
  - On real networks the quality measure is **minimum description length (MDL)**, not partition density, which some of the methods optimize. With c fixed to Ahn's value, NMF is best on 12 of 15 networks. With c chosen automatically, NMFIB is best on 13 of 16.
  - Also tested on the synthetic link-community benchmark (10,000 nodes, two overlapping communities), measuring how well overlapping nodes are recovered (Jaccard index).
  - On the **yeast protein-protein interaction network** (2,640 proteins, 6,600 interactions), the communities found are scored by how many **Gene Ontology** terms are significantly enriched in them.
- **Limitations.** Very large networks such as the Web would need further speed-ups, for example pruning small entries and sparse matrix computation.

## Cite this paper for

- **A generative model for link (edge) communities** fitted by nonnegative matrix factorization, which yields overlapping node communities.
- **Finding the number of link communities automatically** by iterative bipartition (NMFIB).
- **A comparison of link-community methods** (Ball et al., Ahn et al.) on real networks, a synthetic benchmark and a protein-protein interaction network.

## Related papers (Carlos Baquero and co-authors)

- [A Markov Random Walk under Constraint for Discovering Overlapping Communities in Complex Networks]({{ '/papers/markov-random-walk-overlapping-communities/' | relative_url }}). JSTAT 2011, overlapping communities found by a random walk constrained by the annealed network (UEOC).
- [Extending a Configuration Model to Find Communities in Complex Networks]({{ '/papers/extending-configuration-model-communities/' | relative_url }}). JSTAT 2013, a degree-preserving generative model for disjoint and overlapping node communities, also fitted by NMF.
- [Genetic Algorithm with Local Search for Community Mining in Complex Networks]({{ '/papers/genetic-algorithm-local-search-community-mining-ictai/' | relative_url }}). ICTAI 2010, the group's earlier genetic algorithm for community detection (GALS).
- [Genetic Algorithm with a Local Search Strategy for Discovering Communities in Complex Networks]({{ '/papers/genetic-algorithm-local-search-communities-ijcis/' | relative_url }}). IJCIS 2013, earlier community-detection work by the same group: a genetic algorithm for node communities based on modularity.
