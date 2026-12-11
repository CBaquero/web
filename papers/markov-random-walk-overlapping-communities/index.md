---
layout: paper
title: "A Markov Random Walk under Constraint for Discovering Overlapping Communities in Complex Networks"
description: "UEOC ('unfold and extract overlapping communities') finds overlapping communities one at a time, starting from the highest-degree unassigned node. A Markov random walk from that node, constrained by the network's annealed (degree-preserving random) counterpart, makes its community stand out. A cutoff based on conductance then extracts the community. It has one parameter, the walk length, needs no prior knowledge of the community structure, and beats or matches CPM and LFM on Newman and LFR benchmarks and on real networks."
authors: ["Di Jin", "Bo Yang", "Carlos Baquero", "Dayou Liu", "Dongxiao He", "Jie Liu"]
venue: "Journal of Statistical Mechanics: Theory and Experiment"
venue_type: journal
volume: 2011
issue: 5
year: 2011
pub_date: "2011/05/31"
publisher: "IOP Publishing and SISSA"
doi: "10.1088/1742-5468/2011/05/P05031"
pdf: /pdf/jin2011-markov-random-walk-overlapping-communities-jstat-authorversion.pdf
pdf_version: "Authors' version as posted to arXiv (1303.5675, March 2013), with IOP's accepted-manuscript statement. It lists the same six authors as the published article."
other_versions:
  - label: "arXiv 1303.5675"
    url: "https://arxiv.org/abs/1303.5675"
keywords: ["overlapping communities", "community detection", "complex networks", "Markov random walk", "annealed network", "configuration model", "conductance", "local community detection", "network dynamics"]
abstract: |
  Detection of overlapping communities in complex networks has motivated recent research in the relevant fields. Aiming this problem, we propose a Markov dynamics based algorithm, called UEOC, which means, "unfold and extract overlapping communities". In UEOC, when identifying each natural community that overlaps, a Markov random walk method combined with a constraint strategy, which is based on the corresponding annealed network (degree conserving random network), is performed to unfold the community. Then, a cutoff criterion with the aid of a local community function, called conductance, which can be thought of as the ratio between the number of edges inside the community and those leaving it, is presented to extract this emerged community from the entire network. The UEOC algorithm depends on only one parameter whose value can be easily set, and it requires no prior knowledge on the hidden community structures. The proposed UEOC has been evaluated both on synthetic benchmarks and on some real-world networks, and was compared with a set of competing algorithms. Experimental result has shown that UEOC is highly effective and efficient for discovering overlapping communities.
bibtex: |
  @article{JinYBLHL11,
    author    = {Di Jin and Bo Yang and Carlos Baquero and Dayou Liu and Dongxiao He and Jie Liu},
    title     = {A Markov random walk under constraint for discovering overlapping communities in complex networks},
    journal   = {Journal of Statistical Mechanics: Theory and Experiment},
    volume    = {2011},
    number    = {5},
    pages     = {P05031},
    year      = {2011},
    doi       = {10.1088/1742-5468/2011/05/P05031}
  }
---

## Summary

In real networks nodes often belong to **several communities at once**. UEOC ("unfold and extract overlapping communities") finds a **cover**, a set of possibly overlapping communities, by discovering one node's natural community at a time.

- **Main loop.**
  1. Pick the **highest-degree node** not yet in any community.
  2. **Unfold** its community with a constrained random walk.
  3. **Extract** that community with a conductance cutoff.
  4. Repeat until every node belongs to some community. Starting from unassigned nodes avoids rediscovering the same module over and over.
- **Unfolding with a constrained random walk.** A walker starting at the source node tends to stay inside its community within l steps, because few links leave it. A plain l-step walk works on simple networks but fails on harder ones such as LFR graphs, and it is very sensitive to l. UEOC therefore **constrains the walk using the annealed network**, a random graph with the same degree sequence and no community structure. At each step, a node's probability is the walk's probability on the real network **minus** that on the annealed network. Walkers are therefore deterred from leaving the community, the source's community **stands out sharply** (outside nodes often drop to zero), and the process converges quickly.
- **Extraction by conductance.** Using the average probability as a cutoff lets outside nodes in. Instead, nodes are ranked by probability (dropping zeros), and the cut is placed where **conductance** is minimal. Conductance is the number of edges leaving a set divided by the set's volume (sum of degrees), so lower means more community-like.
- **One parameter.** The walk length l; results are insensitive to it beyond about 20 steps. The overall cost is O(Kn²) for K communities and n nodes.
- **Evaluation.** Compared with the **clique percolation method (CPM)** and **LFM**, using NMI extended to overlapping communities.
  - **Newman benchmarks:** UEOC is the most accurate.
  - **LFR benchmarks with overlapping nodes:** UEOC does best with larger communities and stays stable as the mixing parameter grows, while CPM and LFM decline.
  - **Real networks**, measured by average conductance and an extended modularity: UEOC has markedly better average conductance and competitive modularity.

## Cite this paper for

- **Overlapping community detection by a random walk constrained by the annealed (degree-preserving random) network** (UEOC).
- **Extracting a community from random-walk probabilities with a conductance-based cutoff.**
- **A one-parameter, prior-free method for overlapping communities**, compared with CPM and LFM.

## Related papers (Carlos Baquero and co-authors)

- [Ant Colony Optimization with Markov Random Walk for Community Detection in Graphs]({{ '/papers/ant-colony-markov-random-walk-community-detection/' | relative_url }}). PAKDD 2011, community detection by ant colony optimization with random-walking ants.
- [Extending a Configuration Model to Find Communities in Complex Networks]({{ '/papers/extending-configuration-model-communities/' | relative_url }}). JSTAT 2013, overlapping communities from a generative extension of the same degree-preserving null model.
- [Link Community Detection Using Generative Model and Nonnegative Matrix Factorization]({{ '/papers/link-community-detection-generative-model-nmf/' | relative_url }}). PLoS ONE 2014, overlapping communities through link communities.
- [Genetic Algorithm with Local Search for Community Mining in Complex Networks]({{ '/papers/genetic-algorithm-local-search-community-mining-ictai/' | relative_url }}). ICTAI 2010, which also uses Markov random walks, there to build the initial population of a genetic algorithm.
