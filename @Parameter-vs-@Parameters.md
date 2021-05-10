A method annotated with `@Parameter(index = ?)` may not return `java.util.List`.
Use `@Parameters` to define a repeatable positional parameter.

````java
@Parameter(index = 0)
abstract String firstPositionalParameter();

@Parameters
abstract List<String> remainingPositionalParameters();
````

* `@Parameters` does not take the attribute `index`.
* The list `remainingPositionalParameters` will contain any remaining tokens, after the `firstPositionalParameter`.
* There cannot be more than one `@Parameters` annotation per command class.