jbock does not use `null` to represent an absent value. Any return type that is *not* either `Optional`, `OptionalInt`, `OptionalLong` or `OptionalDouble` represents a *required* option (or parameter).

See [JCommander](https://github.com/h908714124/jbock/wiki/JCommander) for an example.