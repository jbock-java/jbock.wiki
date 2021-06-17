jbock doesn't have a way to specify default values. The only "default values" it knows are `Optional.empty()`, `OptionalInt.empty()`, `OptionalLong.empty()` and `OptionalDouble.empty()`.

In particular, jbock will not use a `null` default, and any type that isn't one of the Optional variants mentioned above
represents a *required* option or parameter.

See [JCommander](https://github.com/h908714124/jbock/wiki/JCommander) for an example.