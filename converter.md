Converters can be preferrable to default methods, because exceptions are automatically printed in a user-friendly way.

Exmple converter class:

```java
class BigIntConv extends StringConverter<BigInteger> {

    @Override
    protected BigInteger convert(String token) {
        if (token.startsWith("0x")) {
            return new BigInteger(token.substring(2), 16);
        }
        return new BigInteger(token);
    }
}
```

Usage:

```java
@Parameter(index = 0, converter = BigIntConv.class)
BigInteger number();
```