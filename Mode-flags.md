An `@Option` of type `boolean` is interpreted as a mode flag.
The boolean indicates whether the flag was present on the command line.

````java
@Option(names = { "-n", "--dry-run" })
abstract boolean dryRun();
````

The return type must be `boolean` exactly. `Boolean`, `List<Boolean` or `Optional<Boolean>` will not work. There is no way to define a "repeatable mode flag".
