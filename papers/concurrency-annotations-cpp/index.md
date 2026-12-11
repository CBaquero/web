---
layout: paper
title: "Concurrency Annotations in C++"
description: "CA/C++ extends C++ with synchronous and asynchronous (future-returning) method invocation by threads that are orthogonal to objects, and regulates concurrent invocations with annotations in a separate class hierarchy: per-method access flags switched in pre- and post-actions, plus redefinable predicates. This addresses the inheritance anomaly for both internal and external concurrency."
authors: ["Carlos Baquero", "Francisco Moura"]
venue: "ACM SIGPLAN Notices"
venue_type: journal
volume: 29
issue: 7
firstpage: 61
lastpage: 67
year: 1994
pub_date: "1994/07"
publisher: "ACM"
doi: "10.1145/181593.181603"
pdf: /pdf/baquero1994-concurrency-annotations-sigplan-manuscript.pdf
pdf_version: "Authors' manuscript of 4 February 1994 (the copy formerly on Carlos Baquero's university homepage), with the ACM notice. The published version, dated 6 April 1994, differs only by minor revisions, such as an added mention of ABCL/R2."
keywords: ["concurrent object-oriented programming", "C++", "inheritance anomaly", "synchronization", "concurrency annotations", "asynchronous invocation", "futures", "threads", "method guards"]
abstract: |
  This paper describes CA/C++, Concurrency Annotations in C++, a language extension that regulates method invocations from multiple threads of execution in a shared-memory multiprocessor system. This system provides threads as an orthogonal element to the language, allowing them to travel through more than one object. Statically type-checked synchronous and asynchronous method invocations are supported, with return values from asynchronous invocations accessed through first class future-like objects. Method invocations are regulated with synchronization code defined in a separate class hierarchy, allowing separate definition and inheritance of synchronization mechanisms. Each method is protected by an access flag that can be switched in pre and post-actions, and by a predicate. Both must evaluate to true in order to enable a thread to animate the method code. Flags and method predicates are independently redefinable along the inheritance chain, thus avoiding the inheritance anomaly.
bibtex: |
  @article{BaqueroM94,
    author    = {Carlos Baquero and Francisco Moura},
    title     = {Concurrency Annotations in {C++}},
    journal   = {{ACM} {SIGPLAN} Notices},
    volume    = {29},
    number    = {7},
    pages     = {61--67},
    year      = {1994},
    doi       = {10.1145/181593.181603}
  }
---

## Summary

Concurrent object-oriented languages suffer from the **inheritance anomaly**: synchronization code embedded in classes makes reuse by inheritance hard. **CA/C++** is a C++ extension that keeps synchronization code **separate from functional code** and makes it independently inheritable.

- **Threads orthogonal to objects.** In Kafura and Lavender's taxonomy, CA/C++ is an *unrelated* language: threads can travel through several objects. A method call can be **synchronous**, with the caller's thread running the method, or **asynchronous**, which forks a thread and returns a statically type-checked **future-like** object for the result.
- **Separate annotation hierarchy.** For each class, a concurrency annotation declares extra state, a constructor (start), and for each method a **predicate** (cond) and **pre/post actions**. The translator generates a regulated class with the same public interface that wraps the original class, so client code only needs a syntactic replacement. Annotations see only the public interface of the class they regulate, and the class does not know it is annotated.
- **Two mechanisms.** Each method has an **on/off access flag**, switched in pre- and post-actions (@m+ / @m-), and an optional predicate. A thread may enter a method only if both allow it. Flags handle internal concurrency, and predicates handle state-dependent acceptance.
- **Inheritance anomaly cases.** Using a bounded stack, the paper shows partitioned acceptable states (adding pop2), a history-dependent method (stat, allowed only after 100 operations), and a lock/unlock extension in the style of a mixin. Derived annotations extend predicates (@cond) and actions, and need to know only the method names of their ancestors.
- **Implementation.** A translator built on James Roskind's C++ grammar, using Solaris 2.3 threads on a SparcCenter 2000. Preliminary results showed overheads comparable to those of virtual method calls.

## Cite this paper for

- **CA/C++**: concurrency annotations that separate and independently inherit synchronization code in C++.
- Addressing the **inheritance anomaly** with per-method **access flags** and **predicates**, for both internal and external concurrency.
- Statically typed **asynchronous invocation with futures** in an object-oriented language where threads are orthogonal to objects.

## Related papers (Carlos Baquero and co-authors)

- [Integration of Concurrency Control in a Language with Subtyping and Subclassing]({{ '/papers/concurrency-control-subtyping-subclassing-balloon/' | relative_url }}). USENIX COOTS 1995, with Rui Oliveira and Francisco Moura, which carries the annotations model into Balloon, a language separating types from classes, to solve the inheritance anomaly.
- [Using Structural Characteristics for Autonomous Operation]({{ '/papers/structural-characteristics-autonomous-operation/' | relative_url }}). ACM OSR 1999, a later paper by the same authors.
- [Improving Causality Logging in Mobile Computing Networks]({{ '/papers/improving-causality-logging-mobile-networks/' | relative_url }}). ACM MC2R 1998.
