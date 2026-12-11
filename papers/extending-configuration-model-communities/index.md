---
layout: paper
title: "Extending a Configuration Model to Find Communities in Complex Networks"
description: "ENMM, a generative model for community detection that generalizes the configuration model (the null model of modularity) rather than a blockmodel. The network is decomposed into soft-community subgraphs, each a random graph with its own degree sequence, so the expected degree sequence matches the observed network. Fitted by nonnegative matrix factorization, with the number of communities chosen by consensus clustering seeded by Louvain, it finds both disjoint and overlapping communities. It beats SNMF and BNMTF on LFR benchmarks and real networks."
authors: ["Di Jin", "Dongxiao He", "Qinghua Hu", "Carlos Baquero", "Bo Yang"]
venue: "Journal of Statistical Mechanics: Theory and Experiment"
venue_type: journal
volume: 2013
issue: 9
year: 2013
pub_date: "2013/09/13"
publisher: "IOP Publishing and SISSA Medialab"
doi: "10.1088/1742-5468/2013/09/P09013"
pdf: /pdf/jin2013-extending-configuration-model-communities-jstat-accepted.pdf
pdf_version: "Authors' accepted manuscript (revised after review, August 2013), with IOP's accepted-manuscript statement. Its text matches the published article apart from typesetting and copy-editing. Bo Yang was added as an author after acceptance, so this manuscript lists four authors."
keywords: ["community detection", "overlapping communities", "complex networks", "generative models", "configuration model", "null model", "modularity", "degree sequence", "nonnegative matrix factorization", "consensus clustering", "model selection"]
abstract: |
  Discovery of communities in complex networks is a fundamental data analysis task in various domains. Generative models are a promising class of techniques for identifying modular properties from networks, which has been actively discussed recently. However, most of them cannot preserve the degree sequence of networks, which will distort the community detection results. Rather than using a blockmodel as most current works do, here we generalize a configuration model, namely, a null model of modularity, to solve this problem. Towards decomposing and combining sub-graphs according to the soft community memberships, our model incorporates the ability of describing community structures, something the original model does not have. Also, it holds the property, as with the original model, that fixes the expected degree sequence to be the same as that of the observed network. We combine both the community property and degree sequence preserving into a single unified model, which gets better community results compared with other models. Thereafter, we learn the model using a technique of nonnegative matrix factorization and determine the number of communities by applying consensus clustering. We test this approach both on synthetic benchmarks and on real-world networks, and compare it with two similar methods. The experimental results demonstrate the superior performance of our method over competing methods in detecting both disjoint and overlapping communities.
bibtex: |
  @article{JinHHBY13,
    author    = {Di Jin and Dongxiao He and Qinghua Hu and Carlos Baquero and Bo Yang},
    title     = {Extending a configuration model to find communities in complex networks},
    journal   = {Journal of Statistical Mechanics: Theory and Experiment},
    volume    = {2013},
    number    = {9},
    pages     = {P09013},
    year      = {2013},
    doi       = {10.1088/1742-5468/2013/09/P09013}
  }
---

## Summary

Generative models find communities by fitting a model of how the network was formed. Most are **blockmodels**, which do not preserve the network's **degree sequence**, and this distorts the communities they find in real networks with skewed degrees. This paper starts instead from the **configuration model**, the random-graph null model behind modularity, and extends it so that it can describe communities.

- **The model (ENMM).**
  - Using a soft community membership S, the network is split into one subgraph per community. Node i's degree in community z's subgraph is its degree multiplied by its membership in z.
  - Each subgraph is modelled as a configuration-model random graph with those degrees, and the expected network is the sum of the subgraphs.
  - The **expected degree of every node equals its observed degree**; the paper proves this in an appendix.
  - S gives either a hard partition or **overlapping communities**, by thresholding memberships. The model also handles weighted networks.
- **Fitting.** Minimizing the squared loss between the network and its expected graph becomes a **nonnegative matrix factorization** problem, solved with multiplicative updates.
- **Choosing the number of communities.** **Consensus clustering** (Brunet et al.), searching outward from an initial estimate given by the **Louvain** method.
- **Evaluation.** Compared with two other NMF methods based on squared loss, **SNMF** and **BNMTF**.
  - On **LFR benchmarks** with disjoint communities, ENMM is slightly better than SNMF in NMI, especially at mixing 0.5–0.7. With overlapping communities it is clearly better in generalized NMI, and its advantage grows with the fraction of overlapping nodes. BNMTF was too slow to finish.
  - On **real networks with known communities**, it is best or joint best on five of seven, and much faster than BNMTF.
  - On **networks without ground truth**, it is compared on modularity (hard partitions) and the generalized map equation (overlaps).
- **Relation to modularity.** The objective can be read as a generalization of modularity to overlapping communities. The paper contrasts it with Nicosia et al.'s overlapping modularity and notes that it may inherit modularity's **resolution limit**.

## Cite this paper for

- **A degree-preserving generative model for community detection**: the configuration model (modularity's null model) extended with soft communities, instead of a blockmodel.
- **Detecting both disjoint and overlapping communities** by nonnegative matrix factorization, with the number of communities chosen by consensus clustering.
- **Connecting generative community models to modularity**, including the resolution-limit caveat.

## Related papers (Carlos Baquero and co-authors)

- [A Markov Random Walk under Constraint for Discovering Overlapping Communities in Complex Networks]({{ '/papers/markov-random-walk-overlapping-communities/' | relative_url }}). JSTAT 2011, overlapping communities found by a random walk constrained by the annealed network (UEOC).
- [Link Community Detection Using Generative Model and Nonnegative Matrix Factorization]({{ '/papers/link-community-detection-generative-model-nmf/' | relative_url }}). PLoS ONE 2014, a companion generative model fitted by NMF, for link communities.
- [Genetic Algorithm with a Local Search Strategy for Discovering Communities in Complex Networks]({{ '/papers/genetic-algorithm-local-search-communities-ijcis/' | relative_url }}). IJCIS 2013, modularity-based community detection by a genetic algorithm.
