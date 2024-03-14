Scallop supports three types of options - "standard" options (-a), property options (-Dkey=value), and trailing arguments.

Plain options
-------------

Example definition:

```scala
val apples = opt[Int](default = Some(10), validate = (_ > 0))
```

Here, we defined a simple option, which can be supplied on the command line with `--apples` or `-a`, takes an integer number (which should be greater than 0), and defaults to 10 if not supplied.

Short option name is determined from long name in this case - using the first character. If there are several options, that all start with same character, only the first option will have the short option name. (you can explicitly change this behavior with `short` setting)

In the example, `val apples` contains [[ScallopOption[Int]|Using ScallopOption]], and the underlying value can be accessed by ether calling .apply() or .toOption on it:

```scala
apples() shouldBe 10
apples.toOption shouldBe Some(10)
```

`opt` method takes the type argument, which is used to look up a ValueConverter for the arguments. Default converters are provided for all primitive types (Int, String, Double, ...) and for lists of those types (List[Int]).
 ([[you can define your own custom converter|Custom converters]])

`opt` method arguments are all named and have a default value, so you can omit most of them. The arguments include:

* `name` - Name for new option, used as long option name in parsing, and for option identification.
* `short` - By default, the first character of option name is used for short option name. You can override it by specifying the required character (`short = 'c'`).
* `descr` - Description for the option. Will be printed in help message, carefully formatted to the output width (80 characters by default).
* `default` - Default value to use if option is not found in input arguments. Contains a scala.Option with the default value for the CLI option. Set [[appendDefaultToDescription|Help information printing#append-default-values-to-description]] to show default value in option description.
* `validate` - The function that validates the parsed value.
* `required` - Is this option required? For plain option, this setting defaults to false.
* `argName` - The name of argument to this option, as it will be printed in the help message. Defaults to "arg".
* `hidden` - Hides description of this option from help (this can be useful for debugging options).
* `noshort` - If you want to explicitly forbid any short name for this option.
* `group` - Option group to add this option to.

Special case of plain options are the flag options. They take no arguments, and evaluate to true if option was present on the command line or to false if it was not:

```scala
val verbose = opt[Boolean]()
```


Property arguments
------------------

Scallop allows flexible property arguments definition:

* -Dkey=value
* -D key1=value1 key2=value2
* -Dkey=value key1=value1 key2=value2

And property values can also be typed:

```scala
val properties = props[Double]('D')
// or
val properties = props[Double]() // 'D' is the default name
```

Accessing properties is also easy:

```scala
properties("key") shouldBe Some("value")
properties shouldBe Map("key" -> "value")
```

`props` method also has some more arguments:

* `descr` - Description.
* `keyName` - Name of the "key" part of the argument, as it will appear in the help printout (defaults to "key" - "-Dkey=value").
* `valueName` - Name of the "value" part of the argument.
* `hidden` - If set to true, hides the option from help printout.
* `group` - Option group to add this option to.

If you need, you can have long-named property options, as follows:

```scala
val properties = propsLong("Props") // you can omit "Props" - it's the default
// --Props a=1 b=2
```

The arguments for the long-named property options are the same as for short-named ones.

Trailing arguments
------------------

Scallop supports powerful matching on the trailing arguments. The use cases can range from simple:

```scala
object Conf extends ScallopConf(List("aoeu", "asdf")) {
  val first = trailArg[String]()
  val second = trailArg[String](required = false)
  verify()
}
Conf.first() shouldBe "aoeu"
Conf.second.toOption shouldBe Some("asdf")
```

... to quite tricky cases:

```scala
object Conf extends ScallopConf(
       List("-Ekey1=value1", "key2=value2", "key3=value3",
            "first", "1","2","3","second","4","5","6")) {
  val properties = props[String]('E')
  val firstListName = trailArg[String]()
  val firstList = trailArg[List[Int]]()
  val secondListName = trailArg[String]()
  val secondList = trailArg[List[Double]]()
  verify()
}
Conf.properties("key1") shouldBe "value1"
Conf.firstListName() shouldBe "first"
Conf.secondListName() shouldBe "second"
Conf.firstList() shouldBe List(1,2,3)
Conf.secondList() shouldBe List[Double](4,5,6)
```

In this case, Scallops backtracking parser is clever enough to distinguish the boundaries of the arguments lists.

`trailArg` arguments are not so abundant:

* `name` - the name of the option, as it will appear in summary message. Auto-generated by default.
* `required` - true by default.
* `default` - the value to use if user haven't supplied one. Set [[appendDefaultToDescription|Help information printing#append-default-values-to-description]] to show default value in option description.
* `validate` - validation to be applied to parsed value when verifying.
* `descr` - description of this option, used for help printout.
* `hidden` - if set to true, hides the option from help printout.

Unnamed integer options
-----------------------

Scallop supports integer options as seen for example on GNU `head` and `tail` utils. Example usage:

```scala
object Conf extends ScallopConf(Seq("-42")) {
  val answer = number()
  verify()
}
Conf.answer() shouldBe 42
```

If multiple number options are given, they are assigned in order of initialization:
```scala
object Conf extends ScallopConf(Seq("-1", "-2", "-3")) {
  val first = number()
  val second = number()
  val third = number()
  verify()
}
Conf.first() shouldBe 1
Conf.second() shouldBe 2
Conf.third() shouldBe 3
```

`number` arguments are similar to trail args:

* `name` - the name of the option, as it will appear in summary message. Auto-generated by default.
* `required` - true by default.
* `default` - the value to use if user haven't supplied one. Set [[appendDefaultToDescription|Help information printing#append-default-values-to-description]] to show default value in option description.
* `validate` - validation to be applied to parsed value when verifying.
* `descr` - description of this option, used for help printout.
* `hidden` - if set to true, hides the option from help printout.


'Toggle' options
----------------

Basically, it is a glorified flag option - it can be explicitly set to 'on' or 'off', or left with it's default value.

```scala
object Conf extends ScallopConf(List("--noverbose")) {
  val verbose = toggle("verbose")
  verify()
}
Conf.verbose.toOption shouldBe Some(false)
Conf.verbose.isSupplied shouldBe true
```

`toggle` arguments allow you to fine-tune the behavior:

* `name` - the name of the option, used to generate the possible option names.
* `default` - default value - either `Some(true)` or `Some(false)`. `None` by default. Set [[appendDefaultToDescription|Help information printing#append-default-values-to-description]] to show default value in option description.
* `short` - short name for "positive" version of an option. Defaults to first character of a name.
* `noshort` - if set to `true`, no short versions of the option will be created.
* `prefix` - Prefix to option name, which is used to generate "negative" version of an option. Defaults to "no" ("verbose" -> "noverbose").
* `descrYes` - description for "positive" version of this option.
* `descrNo` - description for "negative" version of this option.
* `hidden` - if set to true, hides the option from help printout.

'Tally' options
---------------
The option that simply counts the number of times it was invoked.
For example, useful if you want to conveniently set verbosity levels:

```scala
object Conf extends ScallopConf(List("-vvv")) {
  val verbose = tally()
  verify()
}
Conf.verbose() shouldBe 3
```

`tally` option accepts the following arguments:

* `name` - Name for new option, used as long option name in parsing, and for option identification.
* `short` - Overload the char that will be used as short option name. Defaults to first character of the name.
* `descr` - Description for this option, for help description.
* `hidden` - If set to true, then this option will be hidden from generated help output.
* `noshort` - If set to true, then this option does not have any short name.
* `group` - Option group to add this option to.

Choice options
--------------
Option that selects from a list of alternatives.

```scala
object Conf extends ScallopConf(List("--fruit", "apple")) {
  val fruit = choice(Seq("apple", "banana", "coconut"))
  verify()
}
Conf.fruit() shouldBe "apple"
```

Arguments are mostly similar to plain options, with the exception of `choices` argument:

* `choices` - List of possible argument values.
* `name` - Name for new option, used as long option name in parsing, and for option identification.
* `short` - By default, the first character of option name is used for short option name. You can override it by specifying the required character (`short = 'c'`).
* `descr` - Description for the option. Will be printed in help message, carefully formatted to the output width (80 characters by default).
* `default` - Default value to use if option is not found in input arguments. Contains a scala.Option with the default value for the CLI option. Set [[appendDefaultToDescription|Help information printing#append-default-values-to-description]] to show default value in option description.
* `required` - Is this option required? For plain option, this setting defaults to false.
* `argName` - The name of argument to this option, as it will be printed in the help message. Defaults to "arg".
* `hidden` - Hides description of this option from help (this can be useful for debugging options).
* `noshort` - If you want to explicitly forbid any short name for this option.
* `group` - Option group to add this option to.

Option name guessing
--------------------

For plain options, trailing arguments and toggle options you can omit the option name, and Scallop
will use the field name (converting camelCase to hyphen-case):

```scala
val apples = opt[Int]()
val name = opt[String]()
```

For properties, you can also omit field names - for short-named properties the default name is 'D', for long-named  - "Props".

Note that option name guessing uses reflection on config object to get value names,
thus obfuscation or excessive optimizations by compiler may break it.
In such cases you will simply need to provide all option names explicitly.

Also option name guessing is not available on Scala Native.

Verification
------------

Scallop should know your full option setup *before* it can start to parse options.
So if you try to extract values from ScallopOption before initialization ended (`verify` method was called),
you'll get an error, as shown here:

```scala
object Conf extends ScallopConf(arguments) {
  val apples = opt[Int]("apples")
  println(apples()) // <- don't do this
  val name = trailArg[String]()
  verify()
}
```

Instead of this, you can prefix all extraction operations with `lazy` keyword. Also, even better, you can use lazy operations on [[ScallopOption| Using ScallopOption]].
