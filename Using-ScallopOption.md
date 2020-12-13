Since I needed somehow detach the option definition and option retreival, I invented ScallopOption.

Basically, it is a lazy wrapper around the standard scala Option, which batches all operations and evaluates the underlying value only as the last resort.

ScallopOption has several lazy methods defined - `map`, `collect`, `filter`, `filterNot`, `orElse`. Also it has almost all other scala.Option methods
on it.

So if you want to multiply the value of the option by 3, you can do it like this:

```scala
val apples = opt[Int]("apples").map(_*3)
```

Toggling the flag option:

```scala
val verbose = opt[Int]("silent").map(!_)
```

Using for-comprehensions:

```scala
val apples = opt[Int]("apples")
val bananas = opt[Int]("bananas")
val weight = for {
  a <- apples
  if a > 2
  b <- bananas
} yield a * 2 + b * 3
```


Extracting values
-----------------

```scala
val apples = opt[Int]("apples")
apples() // Int, throws exception if no value
apples.toOption // Option[Int]
```

Also, calling `isSupplied` on the ScallopOption will tell whether this option was present in the argument line, not read from the default value.
