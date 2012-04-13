By default, Scallop provides you with a pretty-printed help page, version summary, and current option parser state summary.

Version summary
---------------

If user provided "--version" argument, Scallop will print the version message and exit:

```scala
object Conf extends ScallopConf(arguments) {
  version("test 1.2.3 (c) 2012 Mr Placeholder")
  // ... options ...
  verify
}
```

Help page
---------

If user provided "--version" argument, Scallop would print versien message, banner, option usage message, and footer:

```scala
val opts = Scallop(arguments)
  .version("test 1.2.3 (c) 2012 Mr Placeholder") // --version option is provided for you
                                       // in "verify" stage it would print this message and exit
  .banner("""Usage: test [OPTION]... [pet-name]
            |test is an awesome program, which does something funny      
            |Options:
            |""".stripMargin) // --help is provided, will also exit after printing version,
                              // banner, options usage, and footer
  .footer("\nFor all other tricks, consult the documentation!")
  // ... options ...
  .verify
}
```

This can generate the following text:

```
test 1.2.3 (c) 2012 Mr Placeholder
Usage: test [OPTION]... [pet-name]
test is an awesome program, which does something funny      
Options:

-Dkey=value [key=value]...
    some key-value pairs
-d, --donkey  
    use donkey mode
-m, --monkeys  <arg>
-k, --num-limbs  <arg>
    number of libms
-p, --params  <arg>...

For all other tricks, consult the documentation!
```

Any of the elements - version, banner, footer - can be omitted. Just don't specify them :)

Summary
-------

For debugging purposes, sometimes it is useful to look into the current configuration state.

This concern is addressed by `summary` method on ScallopConf:

```scala
println(Conf.summary)
```

The example output:

```
Scallop(-d, --num-limbs, 1, -Dalpha=1, -D, betta=2, gamma=3, Pigeon)
 *  donkey => true
    monkeys => 2
 *  num-limbs => 1
    params => $None$
    debug => $None$
 *  props D => Map(alpha -> 1, betta -> 2, gamma -> 3)
 *  pet name => Pigeon
```

"*" to the left of the option means that it was supplied by user and not read from the default value.