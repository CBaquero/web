---
layout: paper
title: "Integration of Concurrency Control in a Language with Subtyping and Subclassing"
description: "USENIX COOTS 1995 paper on concurrency control in Balloon, an experimental concurrent object-oriented language that separates types (interfaces) from classes (implementations), and subtyping from subclassing. Types carry concurrency-control annotations: 'Delay method Until predicate' activation clauses, which act as a specification for every implementation. Separate controller classes implement the control state and pre- and post-actions (Wrapper ... Inner), and are mixed with operational classes. Because types, operational classes and concurrency control are independently reusable and derivable, the design avoids the inheritance anomaly in both inter-object and intra-object concurrency control. It does so without accept sets or default synchronization counters, and it lets components designed without concurrency, including generic ones, be made concurrent without knowing their internals."
authors: ["Carlos Baquero", "Rui Oliveira", "Francisco Moura"]
venue: "Proceedings of the USENIX Conference on Object-Oriented Technologies (COOTS '95), Monterey, California, June 1995"
venue_type: conference
year: 1995
pub_date: "1995/06"
publisher: "USENIX Association"
publisher_url: "https://www.usenix.org/legacy/publications/library/proceedings/coots95/baquero.html"
pdf: /pdf/baquero1995-concurrency-control-subtyping-subclassing-coots-authorversion.pdf
pdf_version: "Authors' version, lightly revised after the conference (for example, it cites the Balloon language report as completed), re-distilled from the authors' PostScript so the text is searchable. The proceedings version is free on the USENIX site."
other_versions:
  - label: "Proceedings version on USENIX (abstract, PostScript and ASCII text)"
    url: "https://www.usenix.org/legacy/publications/library/proceedings/coots95/baquero.html"
  - label: "Copy in RepositóriUM (University of Minho), hdl 1822/36000"
    url: "https://hdl.handle.net/1822/36000"
keywords: ["concurrent object-oriented programming", "inheritance anomaly", "concurrency control", "subtyping", "subclassing", "separation of types and classes", "Balloon language", "concurrency annotations", "activation guards", "intra-object concurrency", "genericity", "software reuse"]
abstract: |
  This paper describes the integration of concurrency control in Balloon, an object-oriented language that separates the concepts of type and class as well of subtyping and subclassing. Types are interface specifications enriched with concurrency control annotations. Classes are used to implement the operational functionality of types as well as concurrency control mechanisms. Types, classes and concurrency control annotations are independently reusable and derivable. The language takes advantage of this separation to solve the typical problems of the inheritance anomaly.
bibtex: |
  @inproceedings{BaqueroOM95,
    author    = {Carlos Baquero and Rui Oliveira and Francisco Moura},
    title     = {Integration of Concurrency Control in a Language with Subtyping and Subclassing},
    booktitle = {Proceedings of the USENIX Conference on Object-Oriented Technologies (COOTS)},
    address   = {Monterey, California},
    publisher = {USENIX Association},
    month     = jun,
    year      = {1995}
  }
---

## Summary

Adding concurrency control to object-oriented languages tends to break inheritance. Derived classes must rewrite synchronization code embedded in their ancestors, a problem known as the **inheritance anomaly**. This paper shows how **Balloon**, a compiled, statically typed concurrent object-oriented language from the University of Minho, avoids it by **separating types from classes**, and **subtyping from subclassing**.

- **The inheritance anomaly, surveyed.**
  - *Inter-object:* explicit acceptance bodies (as in Ada and CSP) cannot be inherited.
  - *Accept sets:* named abstract states break when new methods appear; adding pop2 to a stack splits the states. Extensible accept sets still expose implementation details.
  - *Guards:* method guards are elegant, but cannot express history-dependent conditions without extra state.
  - *Intra-object:* concurrency control matters for performance, and has been handled with accept sets or synchronization counters.
- **Balloon's model.**
  - **Types** specify interfaces and form the subtype hierarchy.
  - **Classes** implement types, many-to-many, and subclassing is unconstrained code reuse.
  - **Generic components** are derived by explicitly substituting their *nuclear types*.
- **Concurrency control, split three ways.**
  1. **Types are annotated** with concurrency-control methods and activation clauses: `Delay PutLeft Until (AllowLeft() && MayPut() > 0)`. The clauses act as a specification that constrains all implementations of the type.
  2. **Controller classes** ("Controls CIntQueue") hold the control state and **pre- and post-actions** (`Wrapper ... Inner`) around operational methods. They provide both intra-object concurrency (independent operations, such as the two ends of a queue, run in parallel) and inter-object coordination.
  3. **Mix** combines an operational class and its controller (inheritance plus method wrapping) into a class that implements the concurrent type.
- **Result.** Types, operational classes and concurrency control are **independently reusable and derivable**.
  - Subtypes such as a double-ended queue extend the clauses incrementally, without knowledge of ancestors' internals, which may be hidden in a compiled library.
  - Components written without concurrency in mind, including generic ones, can be made concurrent by annotating the type and writing a controller.
  - Unlike related designs, Balloon needs neither accept sets nor default synchronization counters. Counters can be programmed in pre- and post-actions only when needed.
- **Background.** The model refines the authors' earlier Concurrency Annotations (CA) model, prototyped as an extension of C++ on a shared-memory multiprocessor. A Balloon compiler was under development.

## Cite this paper for

- **Separating types from classes, and subtyping from subclassing, to solve the inheritance anomaly** in concurrent object-oriented languages.
- **Concurrency-control annotations on types** (Delay … Until activation clauses) as a specification constraining all implementations.
- **Controller classes mixed with operational classes**, giving independently reusable concurrency control, including for generic components and intra-object concurrency.

## Related papers (Carlos Baquero and co-authors)

- [Concurrency Annotations in C++]({{ '/papers/concurrency-annotations-cpp/' | relative_url }}). ACM SIGPLAN Notices 1994, the earlier Concurrency Annotations model in C++, with annotations kept in a separate class hierarchy, which this paper's design builds on.
