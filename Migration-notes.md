**Migration from 2.x versions:** 
* `Scallop` type-unsafe immutable builder was removed. Instead, use `ScallopConf`. If your use case requires old type-unsafe builder, please raise an issue in the tracker.
* Error messages now go to standard error by default.

**Migration from 1.x versions:** `opt[File]` does not check that file exists anymore. Instead, use `validateFileExists` helper inside your configuration.

**Migration from 0.x versions:** due to deprecation of DelayedInit trait, automatic verification
of configuration objects no longer works - now you must call `.verify()` on your config explicitly
before retrieving options.
Also, if you use subcommands, you will have to add them to parent config explicitly by calling
`.addSubcommand()` method.
