By default, Scallop provides you with a pretty-printed help page, version summary, and current option parser state summary.

Version summary
---------------

If user provided "--version" argument, Scallop will print the version message and exit:

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  version("test 1.2.3 (c) 2012 Mr Placeholder")
  // ... options ...
  verify())
}
```

```sh
$ test --version
test 1.2.3 (c) 2012 Mr Placeholder
```

Help page
---------

If user provided "--help" argument, Scallop would print version message, banner, option usage message, and footer:

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  version("test 1.2.3 (c) 2012 Mr Placeholder")
  banner("""Usage: test [OPTION]... [tree|palm] [OPTION]... [tree-name]
           |test is an awesome program, which does something funny
           |Options:
           |""".stripMargin)
  footer("\nFor all other tricks, consult the documentation!")

  val properties = props[String](descr = "some key-value pairs")
  val verbose = opt[Boolean](descr = "use more verbose output")
  val amount = opt[Int]("amount", descr = "how many objects do you need?")

  val tree = new Subcommand("tree") {
    val height = opt[Double](descr = "how tall should the tree be?")
    val name = trailArg[String]("tree name", descr = "tree name")
  }
  addSubcommand(tree)

  val palm = new Subcommand("palm") {
    val height = opt[Double](descr = "how tall should the palm be?")
    val name = trailArg[String]("tree name", descr = "palm name")
  }
  addSubcommand(palm)

  verify()
}
new Conf(Seq("--help"))
```

This will generate the following text:

```
test 1.2.3 (c) 2012 Mr Placeholder
Usage: test [OPTION]... [tree|palm] [OPTION]... [tree-name]
test is an awesome program, which does something funny
Options:

  -a, --amount  <arg>          how many objects do you need?
  -Dkey=value [key=value]...   some key-value pairs
  -v, --verbose                use more verbose output
  -h, --help                   Show help message
      --version                Show version of this program

Subcommand: tree
  -h, --height  <arg>   how tall should the tree be?
      --help            Show help message

 trailing arguments:
  tree name (required)   tree name

Subcommand: palm
  -h, --height  <arg>   how tall should the palm be?
      --help            Show help message

 trailing arguments:
  tree name (required)   palm name

For all other tricks, consult the documentation!
```

Any of the elements - version, banner, footer - can be omitted. Just don't specify them :)

Also, user can request help for a single subcommand:
for example, `test push --help` argument list will
print help only for `push` subcommand:

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  object push extends Subcommand("push") {
    banner("Update remote refs")
    val all = opt[Boolean]()
    val repo = opt[String]()
    footer("part of git suite")
  }
  addSubcommand(push)

  verify()
}
```

Option groups
-------------

By default all options are output in  alphabetical order.
If you have lots of options in your app you may like to group commonly used
options (by topic, by subsystem, etc). This can be done with option groups, for example:

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  val primaryFruits = group("Primary fruits:")
  val bananas    = opt[Int](descr = "amount of bananas", group = primaryFruits)
  val apples     = opt[Int](descr = "amount of apples", group = primaryFruits)

  val secondaryFruits = group(header = "Secondary fruits:")
  val coconuts   = opt[Int](descr = "amount of coconuts", group = secondaryFruits)
  val dewberries = opt[Int](descr = "amount of dewberries", group = secondaryFruits)

  val zucchini = opt[Int](descr = "amount of zucchini")
  verify()
}
```

Running it will give:

```
 Primary fruits:
  -b, --bananas  <arg>      amount of bananas
  -a, --apples  <arg>       amount of apples

 Secondary fruits:
  -c, --coconuts  <arg>     amount of coconuts
  -d, --dewberries  <arg>   amount of dewberries

  -z, --zucchini  <arg>     amount of zucchini
  -h, --help                Show help message
```

Summary
-------

For debugging purposes, sometimes it is useful to look into the current configuration state.

This concern is addressed by `summary` method on ScallopConf:

```scala
println(Conf.summary)
```

Example output:

```
Scallop(-d, --num-limbs, 1, -Dalpha=1, -D, beta=2, gamma=3, Pigeon)
 *  donkey => true
    monkeys => 2
 *  num-limbs => 1
    params => <None>
    debug => <None>
 *  D => Map(alpha -> 1, beta -> 2, gamma -> 3)
 *  pet name => Pigeon
```

`*` to the left of the option means that it was supplied by user and not read from the default value.

Append default values to description
------------------------------------
Default option values are not automatically appended to option descriptions,
but you can change that behavior by setting `appendDefaultToDescription`:

```scala
object Conf extends ScallopConf(Nil) {
  appendDefaultToDescription = true
  val apples = opt[Int](descr = "amount of apples", default = Some(42))
  verify()
}
```

```
  -a, --apples  <arg>   amount of apples (default = 42)
  -h, --help            Show help message
```

Printing help from code
--------------------

It is as easy as ```conf.printHelp()```.
