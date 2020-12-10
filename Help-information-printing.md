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

Main options
------------

By default, option list is sorted in alphabetical order.
Sometimes, when you have lots of options in your app,
you would want to bring some options to the top.
You can do it with `mainOptions`:

```scala
class Conf(args: Seq[String]) extends ScallopConf(args) {
  mainOptions = Seq(bananas, apples)
  val apples     = opt[Int](descr = "amount of apples")
  val bananas    = opt[Int](descr = "amount of bananas")
  val coconuts   = opt[Int](descr = "amount of coconuts")
  val dewberries = opt[Int](descr = "amount of dewberries")
  verify()
}
```

Running it will give:

```
  -b, --bananas  <arg>      amount of bananas
  -a, --apples  <arg>       amount of apples

  -c, --coconuts  <arg>     amount of coconuts
  -d, --dewberries  <arg>   amount of dewberries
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

Printing help from code
--------------------

It is as easy as ```conf.printHelp()```.
