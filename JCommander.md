# Fields become abstract methods

This list-valued parameter from the [jcommander](https://jcommander.org/) documentation

````java
// JCommander: repeatable option
@Parameter(names = "--host", description = "The host")
private List<String> hosts = new ArrayList<>();
````

would be written like this:

````java
// jbock: repeatable option
@Option(names = "--host", description = "The host")
abstract List<String> hosts();
````

which makes migration pretty straightforward for *repeatable* options.
Most options however are neither repeatable (multiplicity = `0..*`) nor required (multiplicity = `1`),
but *optional* (multiplicity = `0..1`).


# Type change for optional fields

In JCommander, every option or parameter that doesn't set the `required = true` attribute is considered *optional*.
Like this one:

````java
// JCommander: optional option
@Parameter(names = { "-v", "--verbose" }, description = "Level of verbosity")
private Integer verbose = 1;
````

If the `verbose` option is not present in the input array,
JCommander injects a default value into the command instance.
In this case, the default value is the number `1`.
If no such explicit default value were defined, Java's `null` reference would be injected instead.

By contrast, jbock does not inject default values, *except* when the option type is `java.util.Optional`
or one of its cousins `OptionalInt`, `OptionalLong` and `OptionalDouble`.
In particular, jbock never injects `null`.

Consequentially, if the option's type is `Integer`, jbock *will* treat it as a "required option"
(multiplicity = `1`).
There isn't an attribute like JCommander's "required = false" to make it optional anyway.

In order to declare an "optional option" (multiplicity = `0..1`) in jbock, the *type* of the option must change.
`OptionalInt` or `Optional<Integer>` will work.

For example, the following would look like an "optional option" to jbock:

````java
// jbock: optional option
@Option(names = { "-v", "--verbose" }, description = "Level of verbosity")
abstract OptionalInt verbose();
````

but this looks like a "required option":

````java
// jbock: required option
@Option(names = { "-v", "--verbose" }, description = "Level of verbosity")
abstract Integer verbose();
````



<table>
<tr>
<td>[[images/warning.png]]</td>
<td>Note how similar jbock's <em>required</em> option is to JCommander's <em>optional</em> option. When migrating a non-repeatable option or parameter, ask yourself if it is required or not. Then choose the appropriate type. Since most named option are <em>optional</em>, the correct type will probably be <code>Optional&lt;Something&gt;</code>.</td>
</tr>
<td>[[images/check.png]]</td>
<td>In the &quot;jbock: required option&quot; example, if the primitive type <code>int</code> were to be used instead of <code>Integer</code>, the result would be similar. The generated parser would consider <code>abstract int verbose()</code> a <em>required</em> option.</td>
</tr>
</table>

