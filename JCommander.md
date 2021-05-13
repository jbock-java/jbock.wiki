# Notes for JCommander users

### Basic example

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

### Type change for optional fields

Care must be taken with optional fields, which look like this in JCommander:

````java
@Parameter(names = { "-log", "-verbose" }, description = "Level of verbosity")
private Integer verbose = 1;
````

jbock does not have a concept of default values. Not even a `null` default!
So, if you keep using the type `Integer`, for jbock it would mean that this is a required field.

If you want an optional field, like in the jcommander example, the type must change.
`OptionalInt` or `Optional<Integer>` will work.

````java
@Parameter(names = { "-log", "-verbose" }, description = "Level of verbosity")
abstract OptionalInt verbose();
````
