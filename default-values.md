jbock will not assume a default value for any type except `java.util.Optional`, plus `OptionalInt` and friends.

In particular, jbock will not use a `null` default, and any type that isn't `Optional`
represents a *required* option or parameter.

See the [JCommander](https://github.com/h908714124/jbock/wiki/JCommander) page for an example.