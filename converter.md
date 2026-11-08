A custom converter is a static method that returns `Either<String, E>`, where `E` is the type we want to convert to. Example:

```java
@Command
interface MyCommand {

    @Parameter(converter = "parseInstant")
    Instant instant();

    static Either<String, Instant> parseInstant(String token) {
        try {
            return Either.right(Instant.parse(token));
        } catch (Exception e) {
            return Either.left(e.getMessage());
        }
    }
}
```

## In the converter method, any exceptions must be caught.