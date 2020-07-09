Project is cross-compiled using `sbt-crossproject`.

To compile for JVM, use `sbt scallopJVM/compile`. You can set specific Scala version using `sbt "++2.12.11 scallopJVM/compile"`.

To compile for ScalaJS, use `sbt scallopJS/compile`.

To compile for Scala Native, use `sbt scallopNative/compile`.