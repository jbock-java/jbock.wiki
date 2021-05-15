For an optional option or parameter, use a method that returns one of the "optional types":

* `java.util.Optional`
* `java.util.OptionalInt`
* `java.util.OptionalLong`
* `java.util.OptionalDouble`

### If the method does _not_ return one of the optional types, it represents a _required_ option or parameter.

Other types of optional, like guava, are not supported.

Please note that any parameter that isn't `Optional` will be considered required.
This behavior can be be surprising if you've been using other command line parsers before.
See "Type change for optional parameters" in the [JCommander](https://github.com/h908714124/jbock/wiki/JCommander) page.
