### Title
Compartments may play roles which are part of themselves.

### Description
Continuing the argument of [feature 22](https://github.com/max-leuthaeuser/SCROLL/wiki/Implementation-Role-Feature-22), compartments might be allowed to play roles belonging to the same compartments.

### Implementation
E.g.

```scala
class ACompartment extends Compartment {
  class ARole
}

new ACompartment {
  this play new ARole
}
```
(E.g., [CompartmentRoleFeaturesTest.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/tests/src/test/scala/scroll/tests/parameterized/CompartmentRoleFeaturesTest.scala))

### Additional hints
None.