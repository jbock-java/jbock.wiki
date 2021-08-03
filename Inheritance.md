Command classes can inherit annotated methods from ancestor classes and interfaces.

Like this:

````java
interface VerboseCommand {

    @Option(names = {"-v", "--verbosity"})
    OptionalInt verbosity();
}

@Command
abstract class DeleteCommand implements VerboseCommand {

    @Parameter(index = 0)
    abstract Path path();
}
````

Note for gradle users: Only changes in `@Command` or `@Converter`-annotated classes trigger the annotation processing.
In this example, changing class `VerboseCommand` will *not* trigger the annotation processing. Invoke `gradle clean` to ensure full processing.