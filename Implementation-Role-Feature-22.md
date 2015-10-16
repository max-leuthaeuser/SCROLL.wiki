### Title
Compartments may play roles like objects

### Description
Compartments can be seen as entities similar to naturals being able to play roles, as well.

### Implementation
Compartment instances in SCROLL are either anonymously instantiated Traits or classes, hence they can play roles like any other object.

E.g.:
```scala
val transaction = new Transaction(Currency(10.0, "USD"))
// ...
accForStan play new transaction.Source
accForBrian play new transaction.Target
// ...
transaction play new TransactionRole execute()
````

```Transaction``` is a Compartment itself and plays the ```TransactionRole``` inside the banking compartment.

(From: [BankExample.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/examples/src/main/scala/scroll/examples/BankExample.scala))

### Additional hints
None.