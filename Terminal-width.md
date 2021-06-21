By default, a terminal width of 80 columns is assumed. On Linux terminals, this often leaves a lot of empty space on the right side of the screen when the usage information is printed.

If you have a library like [jline](https://github.com/jline/jline3) to determine the actual terminal width, then this information can be passed to the StandardErrorHandler, to make better use of the available space:

````java
public static void main(String[] args) {
  int width = TerminalBuilder.terminal().getWidth();
  DeleteCommand command = new DeleteCommandParser().parse(args)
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
