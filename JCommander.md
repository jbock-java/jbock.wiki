### Notes for jcommander users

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