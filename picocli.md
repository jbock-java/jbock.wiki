If you want to migrate from picocli, please note that jbock treats everything as "required" by default.
The type of all non-required options and parameters must change to some variant of `java.util.Optional`.
There's an in-depth look at this on the [JCommander](https://github.com/h908714124/jbock/wiki/JCommander) page.