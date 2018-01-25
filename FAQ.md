## Frequently Asked Questions and common Pitfalls ##

This site collects some typical problems and pitfalls users of *SCROLL* might encounter.

### *SCROLL* never finds the correct Player / Role instance! ###

*SCROLL* uses a custom ```equal``` and ```hashCode``` implementation for role-playing objects (see [here](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/Compartment.scala#L354)). If you are using Scala Case Classes make sure you understood their identity / comparison mechanism (see the [offical documentation](https://docs.scala-lang.org/tour/case-classes.html)).

### *SCROLL* is never executing my role methods but simply jumps over them! ###

The return type of role method calls is always ```Either[SCROLLError, E]``` where ```E``` is the return type of your role method. Understand how the [Either](http://www.scala-lang.org/api/current/scala/util/Either.html) works.

You may want to check the return value explicitly, e.g.,:

```scala
val core = new Core()

new Compartment {
  val someRole = new Role()
  core play someRole
  val result = +core someRoleMethod()
  result match {
    case Left(error) => handle(error)
    case Right(returnValue) => // do something with it
  }
}
```