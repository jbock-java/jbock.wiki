Option clustering for unix-type flags is supported.

If mode flags `-x` and `-z`, and a unary option `-f` are defined,
the following is valid input

````sh
tar -xzf file.tgz
````
which is shorter than having to type out each option name in full:

````sh
tar -x -z -f file.tgz
````


Set `@Command(unixClustering = true)` to enable unix clustering.
