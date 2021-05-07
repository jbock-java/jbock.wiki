# Notes for jcommander users

### jbock doesn't default to optional

The following example from [jcommander](https://jcommander.org/)

````java
@Parameter(names = "--host", description = "The host")
private List<String> hosts = new ArrayList<>();
````

would be written like this:

````java
@Option(names = "--host", description = "The host")
abstract List<String> hosts();
````

which is easy, but care must be taken with optional field as in

````java
@Parameter(names = { "-log", "-verbose" }, description = "Level of verbosity")
private Integer verbose = 1;
````

jbock doesn't have default values. Not even a `null` default!
So, if you keep using the type `Integer`, for jbock it would mean that this is a required field!

If you want an optional field, like in the jcommander example, it is very important that you have to **change the type** to `OptionalInt` or maybe `Optional<Integer>`:

````java
@Parameter(names = { "-log", "-verbose" }, description = "Level of verbosity")
abstract OptionalInt verbose();
````

### Description
 
If the `description` attribute is missing, jbock will use the method's javadoc as description.
It is also possible to specify the description by using a bundle key:

````java
@Option(names = "--host", bundleKey = "host")
abstract List<String> hosts();
````

and then passing a map of messages to the generated parser as follows:

````java
new DeleteCommand_Parser()
  .withMessages(Collections.singletonMap("host", "The host"))
  .parseOrExit(args);
````

If both are defined, and the bundle contains the given key, `bundleKey` takes precedence over `description`.