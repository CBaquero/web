---
layout: paper
title: "Genetic Algorithm with Local Search for Community Mining in Complex Networks"
description: "The conference version of GALS, a genetic algorithm for community detection that maximizes modularity Q. It uses a graph-based representation (LAR), justified with percolation theory on Erdős–Rényi random graphs, an initial population from Markov random walks, uniform crossover, and a local-search mutation over 'marginal genes'. GALS classifies 99.22% of nodes correctly on Girvan–Newman benchmarks even at zout = 8, where GN, Fast Newman, CPM and FEC degrade. Its running time grows linearly with network size, and it is compared with GN and Fast Newman on seven real networks."
authors: ["Di Jin", "Dongxiao He", "Dayou Liu", "Carlos Baquero"]
venue: "2010 22nd IEEE International Conference on Tools with Artificial Intelligence (ICTAI)"
venue_type: conference
firstpage: 105
lastpage: 112
year: 2010
pub_date: "2010/10"
publisher: "IEEE"
doi: "10.1109/ICTAI.2010.23"
open_copy_url: "https://hdl.handle.net/1822/38054"
open_copy_label: "Open-access copy in RepositóriUM, the University of Minho repository (not hosted here)."
keywords: ["community detection", "community mining", "complex networks", "network clustering", "genetic algorithms", "local search", "modularity", "marginal gene", "locus-based adjacency representation", "percolation", "Markov random walk"]
abstract: |
  Detecting communities from complex networks has triggered considerable attention in several application domains. Targeting this problem, a local search based genetic algorithm (GALS) which employs a graph-based representation (LAR) has been proposed in this work. The core of the GALS is a local search based mutation technique. Aiming to overcome the drawbacks of the existing mutation methods, a concept called marginal gene has been proposed, and then an effective and efficient mutation method, combined with a local search strategy which is based on the concept of marginal gene, has also been proposed by analyzing the modularity function. Moreover, in this paper the percolation theory on ER random graphs is employed to further clarify the effectiveness of LAR presentation; A Markov random walk based method is adopted to produce an accurate and diverse initial population; the solution space of GALS will be significantly reduced by using a graph based mechanism. The proposed GALS has been tested on both computer-generated and real-world networks, and compared with some competitive community mining algorithms. Experimental result has shown that GALS is highly effective and efficient for discovering community structure.
bibtex: |
  @inproceedings{JinHLB10,
    author    = {Di Jin and Dongxiao He and Dayou Liu and Carlos Baquero},
    title     = {Genetic Algorithm with Local Search for Community Mining in Complex Networks},
    booktitle = {22nd {IEEE} International Conference on Tools with Artificial Intelligence, {ICTAI} 2010},
    pages     = {105--112},
    publisher = {{IEEE} Computer Society},
    year      = {2010},
    doi       = {10.1109/ICTAI.2010.23}
  }
---

## Summary

This is the conference paper that introduced **GALS**, a genetic algorithm with local search for finding communities by maximizing **modularity Q**. The [IJCIS 2013 journal version]({{ '/papers/genetic-algorithm-local-search-communities-ijcis/' | relative_url }}) extends it.

- **Representation.** In the **locus-based adjacency representation (LAR)**, each node points to one of its neighbours, and the connected components form the communities. The paper uses **percolation theory on Erdős–Rényi random graphs** to argue why this representation works well.
- **Initial population.** A **Markov random walk** method produces accurate and diverse individuals in which every community is connected. This greatly shrinks the solution space GALS has to search.
- **Operators.**
  - **Uniform crossover** for global search.
  - A **local-search mutation (LSMA)** for local search. It moves **marginal genes**, nodes that no other node points to, so moving one never splits a community. The moves are guided by an analysis showing that the change in Q from moving one node can be judged from that node's neighbourhood.
  - (μ+λ) selection.
- **Evaluation.**
  - **Accuracy** on Girvan–Newman random benchmarks RN(4, 32, 16, zout), against GN, Fast Newman, the clique percolation method (CPM) and FEC. GALS is the most accurate, and at zout = 8 it still classifies **99.22%** of nodes correctly while the others degrade.
  - **Running time** grows linearly with network size (nodes plus edges) when community size is roughly constant, matching the O(cn) analysis.
  - **Seven real networks**, from Zachary's karate club to a scientific collaboration network of 56,276 nodes, comparing modularity with GN and Fast Newman.

## Cite this paper for

- **The original GALS algorithm**: a modularity-maximizing genetic algorithm with a local-search mutation over marginal nodes.
- **Using percolation on random graphs to justify the locus-based adjacency representation** for community detection.
- For the extended version, with more baselines (including Louvain and LFR benchmarks), cite the [IJCIS 2013 paper]({{ '/papers/genetic-algorithm-local-search-communities-ijcis/' | relative_url }}).

## Related papers (Carlos Baquero and co-authors)

- [Ant Colony Optimization with Markov Random Walk for Community Detection in Graphs]({{ '/papers/ant-colony-markov-random-walk-community-detection/' | relative_url }}). PAKDD 2011, community detection by ant colony optimization with random-walking ants.
- [A Markov Random Walk under Constraint for Discovering Overlapping Communities in Complex Networks]({{ '/papers/markov-random-walk-overlapping-communities/' | relative_url }}). JSTAT 2011, overlapping communities found by a random walk constrained by the annealed network (UEOC).
- [Genetic Algorithm with a Local Search Strategy for Discovering Communities in Complex Networks]({{ '/papers/genetic-algorithm-local-search-communities-ijcis/' | relative_url }}). IJCIS 2013, the extended journal version.
- [Link Community Detection Using Generative Model and Nonnegative Matrix Factorization]({{ '/papers/link-community-detection-generative-model-nmf/' | relative_url }}). PLoS ONE 2014, later community-detection work by the same group.
