The `@SuperCommand` annotation can be used to create a command/subcommand structure.
The parser that's created by a `@SuperCommand` will stop parsing after the last `@Param` was read,
and return the remaining tokens as a `String[]` array. This array can then be passed to a standard 
`@Command` or even another `@SuperCommand`.

See [this project](https://github.com/h908714124/aws-glacier-multipart-upload) for example.