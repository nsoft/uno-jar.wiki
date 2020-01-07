Uno-Jar offers a gradle task for use with gradle. Presently this task merely wraps the Ant task. Future versions
of this task will become more consistent with normal gradle behavior. For the moment the following works:

```
plugins {
  id "com.needhamsoftware.unojar" version "0.99"
}

unojar {
  unoJar "build/testJar2.jar"                        // <<< (1)
  manifestAttrs ("Test-Attribute" : "TestValue")     // <<< (2)
  appMainClass "com.needhamsoftware.unojar.TestMain" // <<< (3)
  appFiles {                                         // <<< (4)
    fileset(dir: 'build/classes/java/test') {
      include(name: '**/TestMain.class')
    }
  }
  depLibs {                                          // <<< (5)
    fileset(dir: 'build/libs') {
      include(name: 'libtest.jar')
    }
  }
}
```
Note that the above attribute names differ from the ant task intentionally. The original names used by One-JAR were focused on and corresponded to the internal structure of the final jar file. These names take a user oriented perspective and hopefully make some sense to a user who is unaware of the internal structure of the final jar file.

1. Where to output the final jar file.
1. Supply a groovy map to populate manifest attributes **at the top level** This does NOT add manifest attributes to the jar file containing the application within the uno-jar.
1. This is the preferred method for setting the main application class. This will overwrite anything set using `manifest()`
1. This should specify where to find the `.class` files and any other files that should be available as resources. In a typical gradle project this will be stuff from `build/classes`. This currently has no default, but future versions will likely default to `build/classes/java/main` and `build/resources/main`
1. This should specify the dependent libraries. Presently this has no default, but in the future it will likely default to the runtime configuration for the main project.

Presently there is no way to configure multiple Uno-Jars per project. Future versions will provide a task class that can be appropriately configured to support multiple Uno-Jars 