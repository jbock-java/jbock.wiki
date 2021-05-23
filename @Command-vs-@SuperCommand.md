The SuperCommand annotation was added to enable git-like command/subcommand structures.
It generates a similar parser, with some subtle differences.

````java
@SuperCommand(name = "git")
abstract class GitMainCommand {

    @Option(names = "--git-dir")
    abstract Optional<Path> gitDir();

    @Parameter(index = 0)
    abstract String command();
}
````

* The generated parser will stop parsing after the last `@Parameter` was read, and return the remaining input tokens as an array of strings. So, in the input array, the last option must come before the last parameter.
* The `@Parameters` annotation cannot be used in a SuperCommand.
* The double-dash is not recognized as a special token. For example, if the input array contains the single token `{ "--" }`, the parameter `"--"` will be read.
* There may not be a `@Parameters` annotation.

### See also

* [subcommands](https://github.com/h908714124/jbock/wiki/subcommands)