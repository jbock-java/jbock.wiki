jbock doesn't have a way to specify default values. In particular, jbock will not assume a default value for any type except `java.util.Optional`, `OptionalInt`, `OptionalLong` and `OptionalDouble`.

In particular, jbock will not use a `null` default, and any type that isn't `Optional`
represents a *required* option or parameter.

See [JCommander](https://github.com/h908714124/jbock/wiki/JCommander) for an example.