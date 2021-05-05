The `names` attribute of `@Option` is used to define one or more option names.

````java
@Option(names = {"--verbose", "-v"})
abstract OptionalInt verbosity();
````

Each name must be prefixed with either one or two dashes. The names with two dashes are called gnu options, the others are unix options.
It is an error to define a unix option that consists of more than one character after the leading dash.