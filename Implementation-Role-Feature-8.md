### Title
Roles can play roles

### Description
Consider the example where an employee (role of a person) can be a project leader, which is a role of the employee and now indirectly of the person itself.

### Implementation
Consider [another banking example](https://github.com/max-leuthaeuser/SCROLL/blob/master/examples/src/main/scala/scroll/examples/AnotherBankExample.scala#L69):

```scala
val accForStan = new Account(10.0)
val accForBrian = new Account(0)

val a1 = CheckingsAccount(5)
val a2 = CheckingsAccount(10)

accForStan play a1
accForBrian play a2

a1 play Source()
a2 play Target()
```

Both accounts (core objects/players) play the ```CheckingsAccount``` role, which itself plays the ```Source```/```Target``` role respectively.

### Additional hints
None.