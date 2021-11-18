### Title
Objects may play the same role (type) several times

### Description
Unlike [[feature 3|Implementation-Role-Feature-3]] this does not correspond to multiple classification of an object.
Instead it should be possible that each occurrence of an object in a role is associated with a different state.
E.g. an employee has one salary and one office address per job.

### Implementation
Simply instantiate a role multiple times and attach it.

```scala
val someCoreA = new CoreA()

val someRole1 = new RoleA()
val someRole2 = new RoleA()

someCoreA play someRole1
someCoreA play someRole2
```

(E.g., [CompartmentRoleFeaturesTest.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/tests/src/test/scala/scroll/tests/parameterized/CompartmentRoleFeaturesTest.scala))

### Additional hints
To distinguish between role instances of the same role type SCROLL uses their object identity (```equals```- and ```hashCode```-methods). So be careful when overriding/implementing them manually.