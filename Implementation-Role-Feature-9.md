### Title
Roles can be transferred between objects

### Description
It is useful to drop a role from one player and transfer it to another one. The state should be kept.

### Implementation
```scala
val someCoreA = new CoreA()
val someCoreB = new CoreB()
val someRole = new RoleA()

someCoreA play someRole
someCoreA transfer someRole to someCoreB
```

(From: [RoleFeaturesTest.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/tests/src/test/scala/scroll/tests/RoleFeaturesTest.scala#L37))

### Additional hints
None.