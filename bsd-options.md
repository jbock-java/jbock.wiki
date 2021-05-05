bsd options are single-character options without a leading dash.
jbock does not support bsd options, however it does support option clustering.

So this would not be possible:

````sh
tar xzf file.tgz
````

But this would:

````sh
tar -xzf file.tgz
````