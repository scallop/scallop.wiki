ScallopConf uses the Scallop builder option under the hood.

The builder is a bit more crumbesome to use, requires more boilerplate, but is completely immutable and more flexible - 
for example, you can first define your options and add defferent sets of arguments afterwards (can be also handy if you want to delegate some option definitions to sub-modules).

The example usage of the builder:

```scala
import org.rogach.scallop._;

val opts = Scallop(List("-d","--num-limbs","1"))
  .version("test 1.2.3 (c) 2012 Mr Placeholder") // --version option is provided for you
                                       // in "verify" stage it would print this message and exit
  .banner("""Usage: test [OPTION]... [pet-name]
            |test is an awesome program, which does something funny      
            |Options:
            |""".stripMargin) // --help is provided, will also exit after printing version,
                              // banner, options usage, and footer
  .footer("\nFor all other tricks, consult the documentation!")
  .opt[Boolean]("donkey", descr = "use donkey mode") // simple flag option
  .opt("monkeys", default = Some(2), short = 'm') // you can add the default option
                                                  // the type will be inferred
  .opt[Int]("num-limbs", 'k', 
    "number of libms", required = true) // you can override the default short-option character
  .opt[List[Double]]("params") // default converters are provided for all primitives
                               // and for lists of primitives
  .opt[String]("debug", hidden = true) // hidden parameters are not printed in help
  .props[String]('D',"some key-value pairs") // yes, property args can have types on their values too
  .args(List("-Dalpha=1","-D","betta=2","gamma=3", "Pigeon")) // you can add parameters a bit later
  .trailArg[String]("pet name") // you can specify what do you want to get from the end of 
                                // args list
  .verify
  
opts.get[Boolean]("donkey") should equal (Some(true))
opts[Int]("monkeys") should equal (2)
opts[Int]("num-limbs") should equal (1)
opts.prop[String]('D',"alpha") should equal (Some("1"))
opts.prop[String]('E',"gamma") should equal (None)
opts[String]("pet name") should equal ("Pigeon")
intercept[WrongTypeRequest] {
  opts[Double]("monkeys") // this will throw an exception at runtime
                          // because the wrong type is requested
}

println(opts.help) // returns options description

println(opts.summary) // returns summary of parser status (with current arg values)
```
