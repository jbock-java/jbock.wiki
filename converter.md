In the [DeleteCommand](https://github.com/jbock-java/jbock) example,
the `path` parameter is *required*,
while `verbosity` is *optional*.
The `@Parameter` and `@Option` annotations do not have boolean attributes like
`required` or `optional`.
Instead, the multiplicity is determined by the parameter type.

#### Skew table A: Auto conversion

(option\|param) type           | Multiplicity          | Arity (if option)
------------------------------ | --------------------- | -------------------
`boolean`                      | `0..1` (optional)     | nullary
`Optional<A>`                  | `0..1` (optional)     | unary
`Optional{Int,Long,Double}`    | `0..1` (optional)     | unary
`List<A>`                      | `0..*` (repeatable)   | unary
`A` (exact match)              | `1` (required)        | unary

where `A` must be one of the
[auto types](https://github.com/h908714124/jbock-docgen/blob/master/src/main/java/com/example/hello/JbockAutoTypes.java),
otherwise compilation will fail.

In the `DeleteCommand` example, the type of `path` is `java.nio.file.Path`, which is one of the
auto types, so the last rule applies, making this a required parameter.
The type of `verbosity` is `OptionalInt`, so the third rule applies,
which makes this an optional option.

The `@Option` and `@Parameter` annotations also have an optional attribute
`converter`, which takes a single value of type `Class<?>`.
A converter class must implement `Function<String, E>` or `Supplier<Function<String, E>>` for some `E`.

#### Skew table B: Converter attribute is set

When the converter attribute is set,
then the multiplicity is determined by looking at both the return type and the converter type.

Converter type                       | (option\|param) type                 | Multiplicity         | Arity (if option)
------------------------------------ | ------------------------------------ | -------------------- | ---------------
String -&gt; `M`                     | `Optional<M>`                        | `0..1` (optional)    | unary
String -&gt; `{Integer,Long,Double}` | `Optional{Int,Long,Double}`          | `0..1` (optional)    | unary
String -&gt; `M`                     | `List<M>`                            | `0..n` (repeatable)  | unary
String -&gt; `M`                     | `M`                                  | `1` (required)       | unary
String -&gt; `{Integer,Float,...}`   | `{int,float,...}`                    | `1` (required)       | unary

When none of these rules apply, compilation will fail.

Note for gradle users: Only changes in `@Command` annotated classes trigger the annotation processing. Changing a converter class which is not an inner class of the `@Command` class may not trigger the annotation processing. Invoke `gradle clean` to ensure full processing.