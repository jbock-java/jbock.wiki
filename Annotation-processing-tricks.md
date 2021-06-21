A fast way to re-run the annotation processor is via gradle `classes` task, or maven `compile` task.

Like this (or from IDE):

````sh
./gradlew classes
````

The generated classes will be in the `build` folder. If intellij doesn't "see" the generated class on the classpath, sometimes it's enough to to a "Reload from Disk" on the project root or on the build folder.