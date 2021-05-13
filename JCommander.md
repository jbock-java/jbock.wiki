# Basic JCommander migration

This list-valued parameter from the [jcommander](https://jcommander.org/) documentation

````java
@Parameter(names = "--host", description = "The host")
private List<String> hosts = new ArrayList<>();
````

would be written like this:

````java
@Option(names = "--host", description = "The host")
abstract List<String> hosts();
````

# Type change for optional fields

Care must be taken with optional fields, for example

````java
@Parameter(names = { "-log", "-verbose" }, description = "Level of verbosity")
private Integer verbose = 1;
````

jbock does not have a concept of default values. Not even a `null` default!

If you keep using the type `Integer`, for jbock it would mean that this is a required field.

In order to keep `verbose` an optional option, like in the jcommander example, the type must change.
`OptionalInt` or `Optional<Integer>` will work.

````java
@Parameter(names = { "-log", "-verbose" }, description = "Level of verbosity")
abstract OptionalInt verbose();
````
