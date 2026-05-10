## [scroll](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll) ##

This is the public entry point for applications using *SCROLL*. It provides the public aliases and helpers for
[Compartment](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/package.scala),
[MultiCompartment](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/package.scala),
[DispatchQuery](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/package.scala),
[Many](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/package.scala), and the
multi-dispatch convenience helper `sequenceResults`.

## [internal](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal) ##

This package contains the implementation internals behind the public `scroll` facade. It still most notably provides the
[Compartment](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/compartment/impl/Compartment.scala)
trait and the runtime services that back the DSL.

### [internal.ecore](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/ecore) ###

This package provides the functionality of importing Ecore models via the [ECoreImporter](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/ecore/ECoreImporter.scala) trait.

### [internal.errors](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/errors) ###

Package containing error data classes for *SCROLL*.

### [internal.formal](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/formal) ###

This package contains the Scala reference implementation of the role-based modelling language for Compartment Role Object Models (CROM) and Compartment Role Object Instances (CROI), as well as Constraint Models. The implementation is kept simple, comprehensive, and more importantly close to their formalization. This is an adaption of [formalCROM](https://github.com/Eden-06/formalCROM).

### [internal.graph](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/graph) ###

Package containing the data model of *SCROLL* which are essentially graphs (i.e., the role-playing graph).

### [internal.rpa](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/rpa) ###

This package most notable provides the [RolePlayingAutomaton](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/rpa/RolePlayingAutomaton.scala) for implementing an automaton-based Compartment-specific role lifecycle.

### [internal.support](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/support) ###

Package containing traits complementing the functionality of [Compartment](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/compartment/impl/Compartment.scala) with things like [RelationshipsApi](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/support/RelationshipsApi.scala), [RoleConstraintsApi](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/support/RoleConstraintsApi.scala) or [RoleRestrictionsApi](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/support/RoleRestrictionsApi.scala).

### [internal.util](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/util) ###

Package containing some useful utility classes for *SCROLL* like [memoization](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/util/Memoiser.scala) and [reflection](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/util/ReflectiveHelper.scala).
