In order to do i18n of your command line interface, you need a `Map<String, String>` containing message keys and the corresponding translations.

If you have a `ResourceBundle`, you have to convert it to a map first:

````
private static Map<String, String> toMap(ResourceBundle bundle) {
  return Collections.list(bundle.getKeys()).stream()
    .collect(Collectors.toMap(Function.identity(), bundle::getString));
}
````

Call the `withMessages(Map<String, String>)` method on the generated parser as follows:

````java
public static void main(String[] args) {
  Map<String, String> messages = Map.of("key.apple", "manzana");
  DeleteCommand command = new DeleteCommandParser().parse(List.of(args))
      .orElseThrow(failure -> {
        StandardErrorHandler.builder()
           .withMessages(messages)
           .build().printErrorMessage(notSuccess);
        System.exit(1);
        return new RuntimeException();
     });
  // ...
}
````

In the command class, use the `descriptionKey` attribute to associate the message key with an option or parameter:

````java
@Option(names = "--gateway-host",
        description = "apple",
        descriptionKey = "key.apple")
abstract String gatewayHost();
````