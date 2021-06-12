In the [DeleteCommand](https://github.com/h908714124/jbock) example,
the `path` parameter is *required*,
while `verbosity` is *optional*.
The `@Parameter` and `@Option` annotations do not have boolean attributes like
`required` or `optional`.
Instead, the multiplicity is determined by the parameter type.

#### Skew table A: Auto conversion

Item type                      | Multiplicity          | Arity (if `@Option`)
------------------------------ | --------------------- | ----------
`boolean`                      | `0..1` (optional)     | nullary (mode flag)
`Optional<A>`                  | `0..1` (optional)     | unary
`Optional{Int,Long,Double}`    | `0..1` (optional)     | unary
`List<A>`                      | `0..n` (repeatable)   | unary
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

Type of the converter                           | Item type                            | Multiplicity
----------------------------------------------- | ------------------------------------ | ------------
Function&lt;String, `M`&gt;                     | `Optional<M>`                        | `0..1` (optional)
Function&lt;String, `{Integer,Long,Double}`&gt; | `Optional{Int,Long,Double}`          | `0..1` (optional)
Function&lt;String, `M`&gt;                     | `List<M>`                            | `0..n` (repeatable)
Function&lt;String, `M`&gt;                     | `M`                                  | `1` (required)
Function&lt;String, `{Integer,Float,...}`&gt;   | `{int,float,...}`                    | `1` (required)

When none of these rules apply, compilation will fail.
