---
layout: paper
title: "Collaborative and Privacy-Aware Sensing for Observing Urban Movement Patterns"
description: "Precedence Filters, which combine counting Bloom filters with vector clocks so that a set of sensing nodes (e.g., Bluetooth or Wi-Fi scanners) can estimate aggregate sequences of visits between locations while individuals keep plausible deniability; evaluated on a real Bluetooth sightings data set and synthetic traces."
authors: ["Nelson Gonçalves", "Rui José", "Carlos Baquero"]
venue: "Data Privacy Management and Autonomous Spontaneous Security (DPM 2013)"
venue_type: conference
series: "LNCS 8247"
firstpage: 51
lastpage: 65
year: 2014
pub_date: "2014"
publisher: "Springer"
doi: "10.1007/978-3-642-54568-9_4"
pdf: /pdf/goncalves2014-privacy-aware-sensing-dpm-accepted.pdf
pdf_version: "Author's accepted manuscript (camera-ready, November 2013), with the Springer notice."
keywords: ["privacy", "mobility traces", "urban sensing", "Bluetooth", "Wi-Fi", "Bloom filters", "counting Bloom filters", "vector clocks", "happens-before", "plausible deniability", "Precedence Filters"]
abstract: |
  The information infrastructure that pervades urban environments represents a major opportunity for collecting information about Human mobility. However, this huge potential has been undermined by the overwhelming privacy risks that are associated with such forms of large scale sensing. In this research, we are concerned with the problem of how to enable a set of autonomous sensing nodes, e.g. a Bluetooth scanner or a Wi-Fi hotspot, to collaborate in the observation of movement patterns of individuals without compromising their privacy. We describe a novel technique that generates Precedence Filters and allows probabilistic estimations of sequences of visits to monitored locations and we demonstrate how this technique can combine plausible deniability by an individual with valuable information about aggregate movement patterns.
bibtex: |
  @inproceedings{GoncalvesJB13,
    author    = {Nelson Gon{\c{c}}alves and Rui Jos{\'{e}} and Carlos Baquero},
    title     = {Collaborative and Privacy-Aware Sensing for Observing Urban Movement Patterns},
    booktitle = {Data Privacy Management and Autonomous Spontaneous Security - 8th International Workshop, {DPM} 2013, and 6th International Workshop, {SETOP} 2013, Revised Selected Papers},
    series    = {Lecture Notes in Computer Science},
    volume    = {8247},
    pages     = {51--65},
    publisher = {Springer},
    year      = {2014},
    doi       = {10.1007/978-3-642-54568-9_4}
  }
---

## Summary

Wi-Fi hotspots and Bluetooth scanners spread across a city could reveal how people move between places. They could also become a large-scale tracking system, because personal devices identify their owners. This paper asks how a set of autonomous sensing nodes can **collaborate to observe movement patterns** without compromising individual privacy.

- **Precedence Filters (PFs)** treat scanners as processes and device sightings as events, as in **vector clocks**. Where a vector clock has one integer per process, a PF has one **counting Bloom filter** per scanner.
- **What a sighting does.**
  1. The scanner hashes the device to a set of indices.
  2. It collects the values at those indices from the other scanners and takes the maximum.
  3. It sets its own entries one higher, so that it "dominates".

  Comparing the entries of two scanners at a device's indices then tells whether the device was seen at one place **before** the other.
- **Built-in data degradation.**
  - PFs follow happens-before, so they keep only the **last** sighting at each place. The record for a device is bounded by the number of scanners.
  - The Bloom filters' **false-positive rate** sets the level of privacy. False positives add fictitious transitions, so an individual can **plausibly deny** any reported visit or transition, and sets of indices cannot serve as pseudonyms.
- **Costs.** State is linear in the number of devices per scanner. Communication per sighting is linear in the number of scanners.
- **Evaluation.**
  - New individual and global inaccuracy metrics.
  - A real Bluetooth sightings data set (18 static scanners), plus longer synthetic traces.
  - Results: settings exist where **individual traces are unreliable** (high privacy) while **aggregate transition statistics stay accurate**.

## Cite this paper for

- **Precedence Filters**: counting Bloom filters combined with vector clocks to estimate the order of visits across sensing locations.
- **Privacy-aware urban mobility sensing** with **plausible deniability** for individuals and accurate aggregate movement patterns.
- Using Bloom filter **false positives as a tunable privacy mechanism**.

## Related papers (Carlos Baquero and co-authors)

- [Privacy Preserving Gate Counting with Collaborative Bluetooth Scanners]({{ '/papers/privacy-preserving-gate-counting/' | relative_url }}). OTM Workshops 2011, the earlier work on privacy-preserving counting of unique devices.
- [Scalable Bloom Filters]({{ '/papers/scalable-bloom-filters/' | relative_url }}). Information Processing Letters, 2007.
- [Why Logical Clocks are Easy]({{ '/papers/why-logical-clocks-are-easy/' | relative_url }}). Communications of the ACM, 2016.
