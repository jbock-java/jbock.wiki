An `@Option` of type `boolean` is interpreted as a mode flag, a.k.a nullary option.
The boolean value `false` represents an absent mode flag on the command line.

````java
@Option(names = { "-n", "--dry-run" })
abstract boolean dryRun();
````

The method must return the primitive type `boolean`. `Boolean` or `List<Boolean>` will not work.

There is currently no way to define a "repeatable mode flag".
