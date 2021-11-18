### Title
The sequence of role acquisition and removal may be restricted

### Description
E.g. you are only allowed to be a voter if you are not a prisoner (in some countries).

### Implementation
There is no direct support in SCROLL for this. Of course you can implement your own business-related rules
as plain Scala code between [[role acquiring and removal|Implementation-Role-Feature-5]].

### Additional hints
SCROLL supports defining your own sequences of role acquisition and removal through the usage of [finite state machines](http://doc.akka.io/docs/akka/snapshot/scala/fsm.html).
Have a look at the [RolePlayingAutomaton](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/rpa/RolePlayingAutomaton.scala) and the corresponding [RolePlayingAutomatonTest](https://github.com/max-leuthaeuser/SCROLL/blob/master/tests/src/test/scala/scroll/tests/parameterized/RolePlayingAutomatonTest.scala).