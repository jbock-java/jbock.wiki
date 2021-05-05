### Notes for jcommander users

The following example from [jcommander](https://jcommander.org/)

````java
@Parameter(names = "--host", description = "The host")
private List<String> hosts = new ArrayList<>();
````

would be written like this:

````java
/**
 * The host
 */
@Option(names = "--host")
abstract List<String> hosts();
````

jbock will use the method's javadoc as description.