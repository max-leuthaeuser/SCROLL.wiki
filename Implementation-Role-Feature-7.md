### Title
Unrelated objects can play the same role

### Description
This complements the observations of feature [[3|Implementation-Role-Feature-3]] and [[4|Implementation-Role-Feature-4]].

### Implementation
```scala
val someCoreA = new CoreA()
val someCoreB = new CoreB()

someCoreA play new RoleA()
someCoreB play new RoleA()
```

### Additional hints
None.