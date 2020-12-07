Scallop supports parsing of subcommands - like `git push` and `git pull`, for example .

For example:

```scala
object Conf extends ScallopConf(Seq("-a", "tree", "-b")) {
  val apples = opt[Boolean]("apples")
  object tree extends Subcommand("tree") {
    val bananas = opt[Boolean]("bananas")
  }
  addSubcommand(tree)

  verify()
}

Conf.apples() should equal (true)
Conf.subcommand should equal (Some(Conf.tree))
Conf.subcommands should equal (List(Conf.tree))
Conf.tree.bananas() should equal (true)
```

All the usual operations with options - relationships, `.isSupplied`, etc. - also work transparently.

If needed, you can supply aliases to subcommands:

```scala
object tree extends Subcommand("tree", "alias1", "alias2") {
}
addSubcommand(tree)
```

Note that you can nest subcommands to infinite depth:

```scala
object Conf extends ScallopConf(Seq("sub1", "sub2", "sub3", "sub4", "win!")) {
  object sub1 extendsSubcommand("sub1") {
    object sub2 extends Subcommand("sub2") {
      object sub3 extends Subcommand("sub3") {
        object sub4 extends Subcommand("sub4") {
          val opts = trailArg[List[String]]()
        }
        addSubcommand(sub4)
      }
      addSubcommand(sub3)
    }
    addSubcommand(sub2)
  }
  addSubcommand(sub1)
  verify()
}

Conf.subcommands should equal (List(Conf.sub1, Conf.sub1.sub2, Conf.sub1.sub2.sub3, Conf.sub1.sub2.sub3.sub4))
Conf.sub1.sub2.sub3.sub4.opts() should equal (List("win!"))
```

## Sharing arguments with inheritance

```scala
import org.rogach.scallop._
import org.rogach.scallop.exceptions._
class Conf(args: Seq[String]) extends ScallopConf(args) {
  trait B { _: ScallopConf => // <<< NB: otherwise you will get Option identifier 'o' is not unique (calls `opt` on the parent class `Conf` twice)
    val o = opt[Boolean](name = "o")
  }
  object c1 extends Subcommand("c1") with B
  addSubcommand(c1)
  object c2 extends Subcommand("c2") with B
  addSubcommand(c2)
  verify()
}

new Conf(Seq("c1", "-o")).c1.o() shouldBe true
new Conf(Seq("c2", "-o")).c2.o() shouldBe true
```
