
### Description
 
If the `description` attribute is missing, jbock will use the method's javadoc as description.
It is also possible to specify the description by using a bundle key:

````java
@Option(names = "--host", bundleKey = "host")
abstract List<String> hosts();
````

and then passing a map of messages to the generated parser as follows:

````java
new DeleteCommandParser().parse(args)
  .orElseThrow(notSuccess ->
    StandardErrorHandler.builder(notSuccess)
      .withMessages(Collections.singletonMap("host", "The host"))
      .build().handle());
````

If both are defined, and the bundle contains the given key, `bundleKey` takes precedence over `description`.