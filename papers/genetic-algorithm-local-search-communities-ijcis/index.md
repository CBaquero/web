---
layout: paper
title: "Genetic Algorithm with a Local Search Strategy for Discovering Communities in Complex Networks"
description: "GALS, a genetic algorithm for community detection that maximizes modularity Q. It uses a locus-based adjacency representation, an initial population from Markov random walks, uniform crossover (global search by merging and splitting communities) and a new local-search mutation. The mutation moves only 'marginal' nodes, which can be moved without splitting communities, guided by a proof that the effect on modularity of moving one node can be judged from that node's neighbourhood alone. On Newman and LFR benchmarks and seven real networks (up to about 23,000 nodes), GALS beats or matches FN, FEC, LPA, Louvain (FUA), TGA and GACD in NMI and modularity."
authors: ["Dayou Liu", "Di Jin", "Carlos Baquero", "Dongxiao He", "Bo Yang", "Qiangyuan Yu"]
venue: "International Journal of Computational Intelligence Systems"
venue_type: journal
volume: 6
issue: 2
firstpage: 354
lastpage: 369
year: 2013
pub_date: "2013/03"
publisher: "Atlantis Press and Taylor & Francis"
doi: "10.1080/18756891.2013.773175"
pdf: /pdf/liu2013-genetic-algorithm-local-search-communities-ijcis-published.pdf
pdf_version: "Published version (open access; copyright held by the authors)."
other_versions:
  - label: "arXiv 1303.5909 (March 2013), the same text without the journal headers"
    url: "https://arxiv.org/abs/1303.5909"
keywords: ["community detection", "complex networks", "network clustering", "genetic algorithms", "local search", "modularity", "mutation operator", "marginal gene", "locus-based adjacency representation", "Markov random walk"]
abstract: |
  In order to further improve the performance of current genetic algorithms aiming at discovering communities, a local search based genetic algorithm (GALS) is here proposed. The core of GALS is a local search based mutation technique. In order to overcome the drawbacks of traditional mutation methods, the paper develops the concept of marginal gene and then the local monotonicity of modularity function Q is deduced from each node's local view. Based on these two elements, a new mutation method combined with a local search strategy is presented. GALS has been evaluated on both synthetic benchmarks and several real networks, and compared with some presently competing algorithms. Experimental results show that GALS is highly effective and efficient for discovering community structure.
bibtex: |
  @article{LiuJBHYY13,
    author    = {Dayou Liu and Di Jin and Carlos Baquero and Dongxiao He and Bo Yang and Qiangyuan Yu},
    title     = {Genetic Algorithm with a Local Search Strategy for Discovering Communities in Complex Networks},
    journal   = {International Journal of Computational Intelligence Systems},
    volume    = {6},
    number    = {2},
    pages     = {354--369},
    year      = {2013},
    doi       = {10.1080/18756891.2013.773175}
  }
---

## Summary

Genetic algorithms that detect communities by maximizing **modularity Q** usually rely on random mutation, which searches poorly. **GALS** (genetic algorithm with local search) replaces it with a mutation operator designed for community structure.

- **Representation and initial population.** Each individual is a graph in the **locus-based adjacency representation (LAR)**: each node points to one neighbour, and connected components form communities. A **Markov random walk** method produces an initial population that is accurate, diverse and "safe", meaning every community is connected.
- **Division of labour between operators.**
  - **Uniform crossover** does the global search by merging and splitting communities.
  - **Mutation** does the local search by moving single nodes between communities.
  - (μ+λ) selection keeps the best individuals.
  - Crossover and mutation keep the population safe, which shrinks the search space and speeds up convergence.
- **Marginal genes and local monotonicity of Q.** A **marginal** node is one that no other node points to in the LAR graph. Re-pointing it moves just that node to another community, without merging or splitting communities. The paper proves that when one node changes community and all others stay put, the change in Q depends only on that node's local view. The **local-search mutation (LSMA)** uses this to move marginal nodes greedily, at a cost of O(cn), where c is the average community size.
- **Evaluation.**
  - Compared with FN, FEC, LPA, **FUA (Louvain)**, and two genetic algorithms, TGA and GACD.
  - Accuracy (NMI) on the **Newman** and **LFR** benchmarks.
  - Modularity on **seven real networks**, from the karate club up to an Internet snapshot of 22,963 nodes and 48,436 links, averaged over 50 runs.
  - GALS is competitive with Louvain and better than the other five methods.
- **Limitations and future work.** It is not yet fast enough for networks with millions of nodes, and overlapping communities are not handled.

## Cite this paper for

- **A genetic algorithm for modularity-based community detection** whose mutation is a local search over marginal nodes (GALS).
- **The local monotonicity of modularity**: the change in Q from moving one node depends only on that node's neighbourhood.
- **Pairing crossover for global search with mutation for local search** in evolutionary community detection.

## Related papers (Carlos Baquero and co-authors)

- [Extending a Configuration Model to Find Communities in Complex Networks]({{ '/papers/extending-configuration-model-communities/' | relative_url }}). JSTAT 2013, a generative model by the same group that generalizes modularity's null model.
- [Genetic Algorithm with Local Search for Community Mining in Complex Networks]({{ '/papers/genetic-algorithm-local-search-community-mining-ictai/' | relative_url }}). ICTAI 2010, the conference version that introduced GALS.
- [Link Community Detection Using Generative Model and Nonnegative Matrix Factorization]({{ '/papers/link-community-detection-generative-model-nmf/' | relative_url }}). PLoS ONE 2014, a later community-detection paper by the same group, on link communities.
