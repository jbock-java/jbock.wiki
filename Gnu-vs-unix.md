The `names` attribute of `@Option` is used to define one or more option names.

````java
@Option(names = {"--verbose", "-v"})
abstract OptionalInt verbosity();
````

Each name must be prefixed with either one or two dashes. The names with two dashes are called gnu options, the others are unix options.
A unix option must be a single-character option.