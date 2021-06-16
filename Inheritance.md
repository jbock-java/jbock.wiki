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