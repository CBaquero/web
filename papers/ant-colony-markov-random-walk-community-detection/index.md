---
layout: paper
title: "Ant Colony Optimization with Markov Random Walk for Community Detection in Graphs"
description: "ACOMRW, an ant colony optimization algorithm for community detection (network clustering) that needs no prior number of communities. Each ant takes a Markov random walk, biased by a shared pheromone matrix, to find a local community. At each iteration the ants' solutions are combined (clustering ensemble) to update the pheromone matrix, so links within communities strengthen and links between them weaken until the structure is clear. On Girvan–Newman benchmarks and the karate, dolphin and football networks it is more accurate than GN, Fast Newman and FEC."
authors: ["Di Jin", "Dayou Liu", "Bo Yang", "Carlos Baquero", "Dongxiao He"]
venue: "Advances in Knowledge Discovery and Data Mining: 15th Pacific-Asia Conference (PAKDD 2011)"
venue_type: conference
series: "Lecture Notes in Computer Science, vol. 6635"
firstpage: 123
lastpage: 134
year: 2011
pub_date: "2011/05"
publisher: "Springer"
doi: "10.1007/978-3-642-20847-8_11"
pdf: /pdf/jin2011-aco-markov-random-walk-communities-pakdd-authorversion.pdf
pdf_version: "Authors' accepted manuscript (camera-ready, January 2011), with Springer's accepted-manuscript notice."
keywords: ["community detection", "network clustering", "complex networks", "ant colony optimization", "Markov random walk", "clustering ensemble", "pheromone matrix", "swarm intelligence"]
abstract: |
  Network clustering problem (NCP) is the problem associated to the detection of network community structures. Building on Markov random walks we address this problem with a new ant colony optimization strategy, named as ACOMRW, which improves prior results on the NCP problem and does not require knowledge of the number of communities present on a given network. The framework of ant colony optimization is taken as the basic framework in the ACOMRW algorithm. At each iteration, a Markov random walk model is taken as heuristic rule; all of the ants' local solutions are aggregated to a global one through clustering ensemble, which then will be used to update a pheromone matrix. The strategy relies on the progressive strengthening of within-community links and the weakening of between-community links. Gradually this converges to a solution where the underlying community structure of the complex network will become clearly visible. The performance of algorithm ACOMRW was tested on a set of benchmark computer-generated networks, and as well on real-world network data sets. Experimental results confirm the validity and improvements met by this approach.
bibtex: |
  @inproceedings{JinLYBH11,
    author    = {Di Jin and Dayou Liu and Bo Yang and Carlos Baquero and Dongxiao He},
    title     = {Ant Colony Optimization with Markov Random Walk for Community Detection in Graphs},
    booktitle = {Advances in Knowledge Discovery and Data Mining - 15th Pacific-Asia Conference, {PAKDD} 2011},
    series    = {Lecture Notes in Computer Science},
    volume    = {6635},
    pages     = {123--134},
    publisher = {Springer},
    year      = {2011},
    doi       = {10.1007/978-3-642-20847-8_11}
  }
---

## Summary

**ACOMRW** applies **ant colony optimization** to the network clustering problem (community detection), using **Markov random walks** as the ants' heuristic. It does not need the number of communities in advance.

- **Intuition.** A random walker tends to stay inside its community, because few links leave it. Reinforcing the paths the walkers take strengthens links within communities and weakens links between them.
- **Exploration phase.**
  - The transition probabilities of the random walk are combined with a shared **pheromone matrix**, which starts out uniform.
  - In each iteration every ant walks a few steps from a start node, biased by the pheromone, and returns a local community solution.
  - All the ants' solutions are aggregated into one by **clustering ensemble**, normalized, and blended into the pheromone matrix at an update rate ρ.
  - Over the iterations the ants become more and more directed. The converged pheromone matrix sums up what all ants learned, and rows for nodes in the same community become nearly equal.
- **Partition phase.** Communities are read directly from the converged pheromone matrix. Take a row, keep the nodes whose value exceeds 1/n as one community, remove them, and repeat.
- **Evaluation.**
  - On **Girvan–Newman random benchmarks** RN(4, 32, 16, zout), ACOMRW significantly outperforms **GN**, **Fast Newman** and **FEC**, both in the fraction of nodes classified correctly and in NMI.
  - On three real networks with known communities (**karate club, dolphins, college football**) it also does well, with a closer look at the dolphin network using modularity.

## Cite this paper for

- **Ant colony optimization for community detection** in which the ants walk a Markov random walk and their solutions are merged by clustering ensemble (ACOMRW).
- **Reading communities from a converged pheromone matrix**, without knowing the number of communities in advance.

## Related papers (Carlos Baquero and co-authors)

- [A Markov Random Walk under Constraint for Discovering Overlapping Communities in Complex Networks]({{ '/papers/markov-random-walk-overlapping-communities/' | relative_url }}). JSTAT 2011, random walks again, here constrained by the annealed network to find overlapping communities.
- [Genetic Algorithm with Local Search for Community Mining in Complex Networks]({{ '/papers/genetic-algorithm-local-search-community-mining-ictai/' | relative_url }}). ICTAI 2010, another nature-inspired search for communities, seeded by Markov random walks.
- [Genetic Algorithm with a Local Search Strategy for Discovering Communities in Complex Networks]({{ '/papers/genetic-algorithm-local-search-communities-ijcis/' | relative_url }}). IJCIS 2013, the journal version of the genetic algorithm.
