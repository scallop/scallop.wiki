If you get the following error in Scala.js or Scala-Native.

```
org.rogach.scallop.exceptions.OptionNameGuessingFailure: Failed to guess option name for one of the options
        at java.lang.Throwable.fillInStackTrace(Unknown Source)
        at org.rogach.scallop.exceptions.OptionNameGuessingFailure.init(Unknown Source)
        at org.rogach.scallop.ScallopConfBase.verifyConf(Unknown Source)
        at org.rogach.scallop.ScallopConfBase.verify(Unknown Source)
        at ch.epfl.scala.accessible.Conf.init(Unknown Source)
        at ch.epfl.scala.accessible.Main$.main(Unknown Source)
        at <none>.main(Unknown Source)
        at <none>.__libc_start_main(Unknown Source)
        at <none>._start(Unknown Source)
```

This is because those platform does not have java-style reflection support.

You need to provide the opt's name, as in:

```scala
    val conf = new ScallopConf(List("-a","3", "some-name")) {
      val apples = opt[Int]("apples")
      val name = trailArg[String]("name")
      verify()
    }
    assert(conf.apples() == 3)
    assert(conf.name() == "some-name")
```
