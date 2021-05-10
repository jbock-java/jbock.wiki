bsd options are single-character options without a leading dash.
jbock does not support bsd options, however it does support option clustering.

So this command line will always be invalid:

````sh
tar xzf file.tgz
````

But this is possible, if you define options `-x`, `-z` and `-f`:

````sh
tar -xzf file.tgz
````