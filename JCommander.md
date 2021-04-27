### Notes for jcommander users

The following example from [jcommander](https://jcommander.org/)

````java
@Parameter(names = "-host", description = "The host")
private List<String> hosts = new ArrayList<>();
````

would be written as follows with jbock:

````java
@Option("host")
abstract List<String> hosts();
````
