Use `@Parameters` to define a repeatable (multiplicity = `0..*`) positional item (option or parameter).
The item type must be `List<E>`, where `E` is the output type of the associated converter,
or one of the auto types.

````java
@Parameter(index = 0)
abstract String firstPositionalParameter();

@Parameters
abstract List<String> remainingPositionalParameters();
````

* `@Parameters` does not take the attribute `index`. You can think of it as automatically taking the
   greatest defined index, plus one.
* There cannot be more than one `@Parameters` annotation per command class.