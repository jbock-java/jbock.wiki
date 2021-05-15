Call the `withMessages(Map<String, String>)` method on the generated parser,
with a map created from the bundle:

````java
public static void main(String[] args) {
  ResourceBundle bundle = ResourceBundle.getBundle("myResource");
  DeleteCommand c = new DeleteCommand_Parser()
    .withMessageMap(toMap(bundle))
    .parseOrExit(args);
  // ...
}

private static Map<String, String> toMap(ResourceBundle bundle) {
  return Collections.list(bundle.getKeys()).stream()
    .collect(Collectors.toMap(Function.identity(), bundle::getString));
}
````
