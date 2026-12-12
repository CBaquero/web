---
layout: paper
title: "A Study on Aggregation by Averaging Algorithms"
description: "One-page poster abstract (EuroSys 2007) comparing three distributed averaging algorithms (push-sum, push-pull and Distributed Random Grouping) in a common simulator. These algorithms estimate aggregates such as network size by iteratively averaging values between neighbours. Earlier simulations made each pairwise exchange atomic. Modelling exchanges as separate messages exposes interleavings in which push-pull loses mass, breaking the invariant that the values sum to a constant, so it converges to a wrong value; push-sum is unaffected. The abstract proposes two fixes, push-pull-ordered-wait and push-pull-back-cancellation, which restore atomicity at some cost in convergence speed. Convergence is evaluated on random and mesh topologies, by rounds and by messages sent."
authors: ["Paulo Jesus", "Carlos Baquero", "Paulo Sérgio Almeida"]
venue: "EuroSys 2007 poster session, Lisbon, Portugal, March 2007"
venue_type: conference
year: 2007
pub_date: "2007/03"
pdf: /pdf/jesus2007-study-aggregation-averaging-eurosys-poster.pdf
pdf_version: "Authors' one-page poster abstract (February 2007), with a notice of the poster session."
keywords: ["distributed aggregation", "averaging algorithms", "gossip", "push-sum", "push-pull", "distributed random grouping", "mass conservation", "network size estimation", "simulation", "sensor networks", "ad hoc networks"]
abstract: |
  With the advent of multihop ad-hoc networks, sensor networks and large scale overlay networks, there is a demand for tools that can abstract meaningful system properties from given assemblies of nodes. Distributed aggregation algorithms allow the evaluation of properties such as: network size; total storage capacity; average load; and majorities.

  A useful class of aggregation algorithms is based on averaging techniques. Such algorithms start from a set of input values spread across the nodes, and iteratively average the values in neighbour nodes that are able to communicate. Eventually all nodes will converge to the same value and can estimate some useful metric. For instance, if one node starts with input 1 and all other nodes with input 0, eventually all nodes will end up with the same value v and the aggregate property network size can be estimated by the fraction 1/v.

  In this evaluation we will consider three representative averaging algorithms and compare their behaviour in a common simulation environment. The selected algorithms are push-sum, push-pull and DRG. To our knowledge this the first extensive comparison of averaging algorithms.
bibtex: |
  @misc{jesus2007study,
    author       = {Paulo Jesus and Carlos Baquero and Paulo S{\'e}rgio Almeida},
    title        = {A Study on Aggregation by Averaging Algorithms},
    howpublished = {Poster abstract, EuroSys 2007, Lisbon, Portugal},
    month        = mar,
    year         = {2007}
  }
---

## Summary

**Averaging algorithms** estimate global properties of large networks, such as network size, total storage, average load or majorities. Nodes repeatedly average their values with neighbours until all converge. If one node starts at 1 and the rest at 0, each node ends with v, and estimates the network size as 1/v. This poster abstract compares three representative algorithms in a **common simulation environment**. The algorithms are **push-sum** (Kempe, Dobra and Gehrke), **push-pull** (Jelasity, Montresor and Babaoglu) and **DRG**, Distributed Random Grouping (Chen, Pandurangan and Xu). The authors describe this as the first extensive comparison of averaging algorithms.

- **A hidden flaw in push-pull.** Previous simulations made each pairwise averaging step **atomic**. When an exchange is instead simulated as a sequence of messages, executions can **interleave**, and push-pull can **lose mass**. The sum of all values no longer stays constant, so the algorithm **converges to a wrong value**. Push-sum, the earlier algorithm, does not have this problem.
- **Fixes.** Two variants restore atomicity, at some cost in convergence speed from waiting or cancelled exchanges:
  - **push-pull-ordered-wait**;
  - **push-pull-back-cancellation**.
- **Evaluation.**
  - Topologies: a **random network**, where nodes talk only to a small set of neighbours (more realistic than choosing any node in the network), and a **mesh network** for proximity-based connectivity.
  - Convergence (root mean square error) is measured by **rounds**, a proxy for time, and by **messages sent**, a proxy for energy.
  - In the abstract's figure on the random network, push-pull's error stops falling at a non-zero level, while push-sum and DRG keep converging.

## Cite this paper for

- **The mass-loss flaw of push-pull averaging under non-atomic, message-level execution**, and two corrected variants.
- **An early side-by-side simulation comparison** of push-sum, push-pull and Distributed Random Grouping on random and mesh topologies.

## Related papers (Carlos Baquero and co-authors)

- [ID Generation in Mobile Environments]({{ '/papers/id-generation-mobile-environments/' | relative_url }}). CSMU 2006 poster, the authors' earlier work on unique IDs that needs network size estimation, the motivation for this aggregation study.
- [Dependability in Aggregation by Averaging]({{ '/papers/dependability-aggregation-averaging/' | relative_url }}). INForum 2009, the full study that extends this comparison to asynchrony, message loss and node failure.
- [Flow Updating: Fault-Tolerant Aggregation for Dynamic Networks]({{ '/papers/flow-updating/' | relative_url }}). Journal of Parallel and Distributed Computing 2015, the authors' later averaging algorithm, whose idempotent flow updates tolerate message loss, node crashes and churn.
- [Fault-Tolerant Aggregation by Flow Updating]({{ '/papers/fault-tolerant-aggregation-flow-updating/' | relative_url }}). DAIS 2009, the first paper on Flow Updating.
- [A Survey of Distributed Data Aggregation Algorithms]({{ '/papers/survey-distributed-data-aggregation/' | relative_url }}). IEEE Communications Surveys & Tutorials 2015, a broad survey that covers averaging algorithms.
