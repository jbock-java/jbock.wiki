### Type change for optional fields

If you want to migrate from picocli, please note that jbock treats everything as "required" by default.
The type of all non-required options and parameters must change to some variant of `java.util.Optional`.

See the [JCommander](https://github.com/h908714124/jbock/wiki/JCommander) wiki page for an example.

Here's a list of things that jbock might be doing better than picocli:

* The generated parser is much smaller than picocli, can be as small as 206 lines / 5.5kB in source form, if you define few options. For comparison, picocli is currently around 18.4k lines / 1.2MB.
* No runtime dependency.
* You can read and debug your parsing loop directly.
* I have not measured it yet, but it should be substantially faster.
* Parser configuration is validated at compile time, so that's one less thing that can go wrong.