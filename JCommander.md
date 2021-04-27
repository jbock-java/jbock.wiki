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

Note however that jbock requires gnu-style options, i.e. with double dash.
So the following would be invalid input for the generated parser:

````
-host host1 -host host2
````

but these would work:

````
--host host1 --host host2
--host=host1 --host=host2
````