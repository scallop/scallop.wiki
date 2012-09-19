By default, if Scallop encounters "--help" in arguments, it prints help and exits. Same for "--version".

But sometimes it is good to have finer control over all those cases, so there is LazyScallopConf. 
Unlike ScallopConf, it does not verify setup at the end of construction, but waits until the call to `initialize` method,
where developer can handle all the needed errors. For example:

```scala
val conf = new LazyScallopConf(args) {
  // option definitions
}
conf.initialize {
  case Help =>
  case Version =>
  case Exit() => // catches both Help and Error
  case ScallopException(message) => // catches all excepitons
  case RequiredOptionNotFound(optionName) => 
    // you can also conveniently match on exceptions
}
```