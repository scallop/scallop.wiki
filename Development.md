Project is cross-compiled using `sbt-crossproject`.

To compile for JVM, use `sbt jvm/compile`. You can set specific Scala version using `sbt "++2.12.2 jvm/compile"`.

To compile for ScalaJS, use `sbt js/compile`.

To compile for Scala Native, use `sbt native/compile`.