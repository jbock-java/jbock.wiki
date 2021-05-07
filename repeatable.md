To declare a repeatable option, use a method that returns `java.util.List`.

````java
@Option(names = { "-h", "--header" })
abstract List<String> header();
````

For the repeatable positional parameter, the `@Parameters` annotation must be used:

````java
@Parameter
abstract List<String> pathspec();
````

There can only be one repeatable positional parameter per class.

Other collections are not supported. The type must be `java.util.List` exactly. Not even `java.util.ArrayList` will work.