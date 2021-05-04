Call the `withMessages(Map<String, String>)` method on the generated parser,
with a map created from the bundle:

````java
Map<String, String> toMap(ResourceBundle bundle) {
  return Collections.list(bundle.getKeys()).stream()
    .collect(Collectors.toMap(Function.identity(), bundle::getString));
}
````
