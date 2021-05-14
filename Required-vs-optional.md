For an optional option or parameter, use a method that returns one of the "optional types":

* `java.util.Optional`
* `java.util.OptionalInt`
* `java.util.OptionalLong`
* `java.util.OptionalDouble`

### If the method does _not_ return one of the optional types, it represents a _required_ option or parameter.

Other types of optional, like guava, are not supported.

See the [JCommander](https://github.com/h908714124/jbock/wiki/JCommander) page for a concrete example.
