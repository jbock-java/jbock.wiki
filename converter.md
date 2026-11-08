A custom converter is a static method that returns `Either<String, E>`, where `E` is the type we want to convert to. Example:

```java
@Command
interface MyCommand {

    @Parameter(converter = "parseBoolean")
    Boolean myBool();

    static Either<String, Boolean> parseBoolean(String token) {
        return Either.right(Boolean.valueOf(token));
    }
}
```