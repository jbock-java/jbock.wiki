Use `@Parameters` to define a repeatable positional item (option or parameter).
The item type must be `List<E>`, where `E` is the type of the associated converter,
or one of the auto types.

````java
@Parameter(index = 0)
abstract String firstPositionalParameter();

@Parameters
abstract List<String> remainingPositionalParameters();
````

* `@Parameters` does not take the attribute `index`. It automatically takes the
   greatest defined index, plus one.
* There cannot be more than one `@Parameters` annotation per command class.