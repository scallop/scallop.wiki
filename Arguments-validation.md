Sometimes, you need to define some relationship between your options - like "there should be only one option defined from this set". Scallop provides a mechanism for this.

Option depends on any option in a list
--------------------------------------

This relationship means that if option `A` is supplied, at least one of the options (`B`, `C`, ...) must be supplied.

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  val apples = opt[Int]()
  val bananas = opt[Int]()
  val coconuts = opt[Int]()
  dependsOnAny(apples, List(bananas, coconuts))
  verify()
}
```

Depending on all options in a list
----------------------------------

This relationship means that if option `A` is supplied, all of the options (`B`, `C`, ...) must be supplied.

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  val apples = opt[Int]()
  val bananas = opt[Int]()
  val coconuts = opt[Int]()
  dependsOnAll(apples, List(bananas, coconuts))
  verify()
}
```

Conflicting options
-------------------

This relationship means that if option `A` is supplied, none of the options (`B`, `C`, ...) must be supplied.

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  val apples = opt[Int]()
  val bananas = opt[Int]()
  val coconuts = opt[Int]()
  conflicts(apples, List(bananas, coconuts))
  verify()
}
```

Mutually exclusive
------------------

This relationship means that there should be either one or zero options defined.

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  val apples = opt[Int]()
  val bananas = opt[Int]()
  mutuallyExclusive(apples, bananas)
  verify()
}
```

Exactly one
-----------

This relationship means that exactly one option must be defined.

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  val apples = opt[Int]()
  val bananas = opt[Int]()
  requireOne(apples, bananas)
  verify()
}
```

Codependent
-----------

This relationship means that either none or all options should be defined.

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  val apples = opt[Int]()
  val bananas = opt[Int]()
  codependent(apples, bananas)
  verify()
}
```

Custom validation
-----------------

There are cases, when relationship between options and their values in not as simple as
codependency, and some fancy cross-option validation is required.

`validate` and `validateOpt` methods were created to address this concern. `validate` requires that an option be set, so it should only be used for required options or options with a default.

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  val apples = opt[Int]()
  val bananas = opt[Int]()
  validate (apples, bananas) { (a,b) =>
    if (a + b > 15) Right(())
    else Left("Not enough :(")
  }
  validateOpt (apples, bananas) {
    case (Some(a), None) => Left("I want to eat bananas with my apples!")
    case _ => Right(())
  }
  verify()
}
```

`validate` and `validateOpt` methods are provided up to the arity of 7.
Calling `validate` automatically
defines a codependent relationship on all of the provided options.

Note that in case of validation failure, Left with error message is returned.
This message will be wrapped in resulting exception
and presented to the user.

File validation helpers
-----------------------
You can create `java.io.File` options, and string arguments will be automatically
converted to `File` instances.

There are four helpers available to simplify common file argument scenarios:
* validateFileExists
* validateFileDoesNotExist
* validateFileIsDirectory
* validateFileIsFile

Example usage:
```scala
object Conf extends ScallopConf(List("--output", "answer.txt")) {
  val output = opt[File]()
  validateFileDoesNotExist(output)
}
```
