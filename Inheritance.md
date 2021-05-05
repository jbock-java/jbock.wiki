Command and SuperCommand classes can inherit annotated methods from abstract ancestor classes.

Like this:

````java
abstract class AbstractCommand {

    @Parameter(index = 0)
    abstract Path path();
}

@Command
abstract class DeleteCommand extends AbstractCommand {

  @Option(names = {"-v", "--verbosity"})
  abstract OptionalInt verbosity();
}
````