A method annotated with `@Parameter(index = ?)` may not return `java.util.List`.
Use `@Parameters` to define a repeatable positional parameter.

* `@Parameters` does not take the attribute `index`.
* There cannot be more than one `@Parameters` annotation per command class.