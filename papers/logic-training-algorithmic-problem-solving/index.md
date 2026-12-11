---
layout: paper
title: "Logic Training through Algorithmic Problem Solving"
description: "Report on a one-week workshop at the University of Minho, in July 2010, that taught 13 high-school students calculational logic and algorithmic problem solving through recreational problems. The tools were the Alloy Analyzer for bounded exploration, pen-and-paper calculation for definitive answers, and NetLogo for simulation. The unifying example was the chameleons of Camelot, solved with a modulo-3 invariant. Student feedback suggests calculational logic can be taught at high-school level."
authors: ["João F. Ferreira", "Alexandra Mendes", "Alcino Cunha", "Carlos Baquero", "Paulo Silva", "Luís S. Barbosa", "José N. Oliveira"]
venue: "Tools for Teaching Logic (TICTTL 2011)"
venue_type: conference
series: "Lecture Notes in Computer Science"
volume: 6680
firstpage: 62
lastpage: 69
year: 2011
pub_date: "2011/06"
publisher: "Springer"
doi: "10.1007/978-3-642-21350-2_8"
pdf: /pdf/ferreira2011-logic-training-ticttl-authorversion.pdf
pdf_version: "Authors' accepted manuscript (revised after review, March 2011), with the Springer notice. Its text is identical to the authors' version in RepositóriUM (hdl.handle.net/1822/15270)."
other_versions:
  - label: "Authors' version in RepositóriUM, University of Minho"
    url: "https://hdl.handle.net/1822/15270"
keywords: ["logic education", "calculational logic", "algorithmic problem solving", "invariants", "Alloy", "NetLogo", "high-school education", "recreational mathematics", "MathIS"]
abstract: |
  Although much of mathematics is algorithmic in nature, the skills needed to formulate and solve algorithmic problems do not form an integral part of mathematics education. In particular, logic, which is central to algorithm development, is rarely taught explicitly at pre-university level, under the justification that it is implicit in mathematics and therefore does not need to be taught as an independent topic. This paper argues in the opposite direction, describing a one-week workshop done at the University of Minho, in Portugal, whose goal was to introduce to high-school students calculational principles and techniques of algorithmic problem solving supported by calculational logic. The workshop resorted to recreational problems to convey the principles and to software tools, the Alloy Analyzer and Netlogo, to animate models.
bibtex: |
  @inproceedings{FerreiraMCBSBO11,
    author    = {Jo{\~{a}}o F. Ferreira and Alexandra Mendes and Alcino Cunha and Carlos Baquero and Paulo Silva and Lu{\'{\i}}s Soares Barbosa and Jos{\'{e}} Nuno Oliveira},
    title     = {Logic Training through Algorithmic Problem Solving},
    booktitle = {Tools for Teaching Logic, Third International Congress, {TICTTL} 2011},
    series    = {Lecture Notes in Computer Science},
    volume    = {6680},
    pages     = {62--69},
    publisher = {Springer},
    year      = {2011},
    doi       = {10.1007/978-3-642-21350-2_8}
  }
---

## Summary

Logic is central to developing algorithms, yet it is rarely taught explicitly before university, on the grounds that it is implicit in mathematics. The paper argues the reverse: **algorithmic problem solving** with goal-directed, **calculational** reasoning, in the tradition of Dijkstra, Gries and the algebra of programming, is a good way to train logic skills. It reports on a case study.

- **The workshop.** It ran for one week in July 2010 at the University of Minho, with 13 high-school students aged 14–17, in 3-hour sessions with three strands:
  - **Alloy Analyzer.** Relational modelling, building on the set theory students already know, and SAT-based bounded exploration. One example was "can someone be their own step-grandfather?".
  - **Pen-and-paper calculational logic.** Concision, symmetry, invariants and river-crossing problems. Portia's caskets puzzle was solved as simultaneous Boolean equations, by analogy with equations on numbers, in a few lines of calculation using associativity of ≡.
  - **NetLogo.** Emergent behaviour in simple models: forest fires and their density phase transition, segregation, soil erosion.
- **One problem across all three strands: the chameleons of Camelot.** Chameleons of three colours meet in pairs of different colours, and both change to the third colour. Which initial counts can end with every chameleon the same colour?
  - Alloy finds successful meeting sequences, but its bounded checks cannot prove impossibility.
  - A pen-and-paper loop model with nondeterministic choice yields the **invariant**: some two of the counts are congruent modulo 3. This settles when a single colour is impossible, and explains why Alloy found no solutions in those cases.
  - A spatial NetLogo simulation shows that random encounters rarely converge, even when convergence is possible.
- **Feedback.** An anonymous open-answer survey found that expectations were exceeded. Students were surprised by the link between programming and solving logic problems, solved the logic puzzle easily, and applied invariants by themselves by the end of the week. The authors caution that a single small experiment does not support general conclusions.

## Cite this paper for

- **Teaching logic before university through algorithmic problem solving** and the calculational method, an experience report from a high-school workshop.
- **Combining tools for teaching:** bounded model finding in Alloy, then calculational proof with invariants for definitive answers, then NetLogo simulation, all on one recreational problem (the chameleons of Camelot).

## Related papers (Carlos Baquero and co-authors)

No other paper on this site is closely related. This one comes from the MathIS project on teaching mathematics and logic through algorithmic problem solving. The other papers on this site are mostly on distributed systems.
