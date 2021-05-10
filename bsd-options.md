bsd options are single-character options without a leading dash.
jbock does not support bsd options, however it does support option clustering.

So this command line will always be invalid (except if you read `xzf` as a positional parameter, which would make the position of the `file.tgz` parameter ambiguous)

````sh
tar xzf file.tgz
````

But this is possible, if you define options `-x`, `-z` and `-f`:

````sh
tar -xzf file.tgz
````