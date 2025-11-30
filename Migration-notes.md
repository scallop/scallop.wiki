**Migration from 5.x versions:**
* Scallop is now built with next Scala LTS compiler (3.7). So if you are compiling your project with Scala compiler version less than 3.7 you need to upgrade your Scala version.\
  According to the compiler team this should be painless (I don't really beleive them, but they left me no other choice - I physically can't cross-build the library for different Scala 3 versions, the artifact name is the same, and I can't stay on older compiler versions because of bugs in backward compatibility on newer compilers).\
  See https://www.scala-lang.org/blog/2022/08/17/long-term-compatibility-plans.html for explanation.

**Migration from 4.x versions:**
* `--help` will now print help even if it is at the end or in the middle of the argument list.

**Migration from 3.x versions:**
* `ScallopHelpFormatter.getOptionLines` (and similar methods) now return `List[Either[String, CliOption]]` instead of `List[Option[CliOption]]`, so if you were overriding some of them you will need to replace `None` with `Left("")` and `Some(opt)` with `Right(opt)`.
* `singleArgConverter2` was removed, use `singleArgConverter` instead;
* `ArgType.V` is now sealed abstract class. No change to the source code should be needed, unless you were doing something particulary nefarious with ValueConverters - in which case please open an issue;
* single and double quoting is now correctly interpreted when reading options from file or stdin (`@file` or `@--` arguments, respectively). If you need to pass single quotes, double quotes or backslashes you will now need to correctly escape them (algorithm is the same as for standard shell).

**Migration from 2.x versions:**
* `Scallop` type-unsafe immutable builder was removed. Instead, use `ScallopConf`. If your use case requires old type-unsafe builder, please raise an issue in the tracker.
* Error messages now go to standard error by default.

**Migration from 1.x versions:** `opt[File]` does not check that file exists anymore. Instead, use `validateFileExists` helper inside your configuration.

**Migration from 0.x versions:** due to deprecation of DelayedInit trait, automatic verification
of configuration objects no longer works - now you must call `.verify()` on your config explicitly
before retrieving options.
Also, if you use subcommands, you will have to add them to parent config explicitly by calling
`.addSubcommand()` method.
