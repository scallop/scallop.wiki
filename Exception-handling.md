By default, if Scallop encounters "--help" in arguments, it prints help and exits. Same for "--version".

But sometimes it is good to have finer control over all those cases - in this cases, you can override `ScallopConf.onError`. For example:

```scala
object Conf extends ScallopConf(args) {

  override def onError(e: Throwable): Unit = e match {
    case Help("") => // main help was called
    case Help(subcommandName) => // help for subcommand was called
    case Version =>
    case Exit() => // catches both Help and Error
    case ScallopException(message) => // catches all excepitons
    case RequiredOptionNotFound(optionName) =>
      // you can also conveniently match on exceptions
    case other => throw other
  }

}
```
