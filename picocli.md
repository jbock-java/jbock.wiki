### Type change for optional fields

If you want to migrate from picocli, please note that jbock treats everything as "required" by default.
The type of all non-required options and parameters must change to some variant of `java.util.Optional`.

See the [JCommander](https://github.com/h908714124/jbock/wiki/JCommander) wiki page for an example.