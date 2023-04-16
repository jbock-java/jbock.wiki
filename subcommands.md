The `SuperCommand` annotation can be used to create a command/subcommand structure.
A `@SuperCommand` parser is similar to a `@Command` parser, but it stops parsing after the last positional parameter was read.
The remaining tokens can then be passed on to another command line parser.

```java
@SuperCommand(
        name = "git",
        description = "Git is software for tracking changes in any set of files.")
interface GitCommand {

  @Parameter(index = 0)
  String command();
}
```

The generated parser will return something that contains both a `GitCommand` and a `String[]` of the remaining tokens:

```java
SuperResult<GitCommand> result = new GitCommandParser().parseOrExit(new String[]{"add", "foo"});
GitCommand gitCommand = result.getCommand(); // "add"
String[] rest = result.getRest();            // ["foo"]
```

The `rest` is a String-array. We can define a "subcommand" to parse it, which is just a normal `@Command`.

```java
@Command(
        name = "git-add",
        description = "Add file contents to the index")
interface AddCommand {
    @VarargsParameter
    List<String> pathspec();

    // more parameters and options...
}
```
