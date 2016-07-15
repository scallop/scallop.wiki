This article describes the most basic usage of Scallop - it is intended to help you get started quickly.

```scala
import org.rogach.scallop._

class Conf(arguments: Seq[String]) extends ScallopConf(arguments) {
  val apples = opt[Int](required = true)
  val bananas = opt[Int]()
  val name = trailArg[String]()
  verify()
}

object Main {
  def main(args: Array[String]) {
    val conf = new Conf(args)  // Note: This line also works for "object Main extends App"
    println("apples are: " + conf.apples())
  }
}
```

This snippet above defined simple configuration, that will parse argument lines like this:

```
--apples 4 --bananas 10 bigBunny
-a 4 -b 10 bigBunny
```

Accessing options is simple:

```scala
conf.apples() should equal (4)
conf.bananas.toOption should equal (Some(10))
conf.name() should equal ("bigBunny")
```

That's it - completely type safe!

Also, you can pass the resulting object into some functions as an argument:

```scala
object Conf extends ScallopConf(arguments) {
  // ... options ...
}
def someInternalFunc(conf:Conf.type) {
  conf.count() should equal (4)
}
someInternalFunc(Conf)
```