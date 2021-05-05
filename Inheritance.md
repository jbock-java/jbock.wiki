Command and SuperCommand classes can inherit annotated methods from abstract ancestor classes.

Like this:

````java
abstract class VerboseCommand {

    @Option(names = {"-v", "--verbosity"})
    abstract OptionalInt verbosity();
}

@Command
abstract class DeleteCommand extends VerboseCommand {

    @Parameter(index = 0)
    abstract Path path();
}
````