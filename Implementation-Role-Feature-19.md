### Title
Roles depend on Compartments

### Description
Roles are dependent on some sort of context. We call them compartments.
A typical example of a compartment is a university, which contains the roles Student and Teacher collaborating in Courses.

### Implementation
Everything in SCROLL happens inside of [Compartement](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/Compartment.scala)s but roles (implemented as standard Scala classes) can be defined or imported from everywhere.

### Additional hints
None.