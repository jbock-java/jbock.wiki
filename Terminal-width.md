Java doesn't have a built-in way to determine the actual number of characters per row in the terminal that launches the JVM. By default, a terminal width of 80 columns is assumed. On many terminals, this leaves a lot of empty space on the right when the usage information is printed.

If you have a library like [jline](https://github.com/jline/jline3) to determine the actual terminal width, then this information can be passed to the StandardErrorHandler, to make better use of the available space:

````java
public static void main(String[] args) {
  int width = TerminalBuilder.terminal().getWidth();
  ParseRequest parseRequest = ParseRequest.standardBuilder(args)
      .withHelpRequested(args.length == 0 || "--help".equals(args[0]))
      .build();
  DeleteCommand command = new DeleteCommandParser().parse(parseRequest)
    .orElseThrow(notSuccess -> {
      int code = StandardErrorHandler.builder()
          .withTerminalWidth(width)
          .build().handle(notSuccess);
      System.exit(code);
      return new RuntimeException();
    });
  // ...
}
````
