The `superCommand` attribute was added to enable git-like command/subcommand structures.
It generates a similar parser, with some subtle differences.

````java
@Command(name = "git", superCommand = true)
abstract class GitMainCommand {

    @Option(names = "--git-dir")
    abstract Optional<Path> gitDir();

    @Parameter(index = 0)
    abstract String command();
}
````

The generated parser will stop parsing after the last positional parameter was read, and return the remaining tokens.

### See also

* [subcommands](https://github.com/h908714124/jbock/wiki/subcommands)
