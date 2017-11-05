## Introduction
Currently, there is a single demo application:<br>
`com.sri.ai.grinder.sgdpllt.application.SymbolicShell`<br>
that can be launched via an executable jar file.

The demo runs in both command line, and graphical, user interface modes:
* Command line user interface mode: `java -jar expresso.jar --console default` (or simply `java -jar PRAiSE.jar`)
* Graphical user interface mode: `java -jar expresso.jar --console gui`

It is preferable to run it in graphical user interface mode, which provides a way to re-use and edit previous commands. The command line user interface mode does not allow it due to Java limitations.

## Details
To update the demo the following steps need to be performed:<br>
* Ensure the latest version of [aic-util](https://github.com/aic-sri-international/aic-util/wiki/Creating-A-Release) has been properly deployed/released before attempting to package up the demo.
* From a clean aic-expresso workspace, with no test failures, run the command:<br>
  `mvn package -DskipTests=true -DskipUnitTests=true`
* This will create a file named (in the `<workspace>/target` directory):<br>
  `aic-expresso-<Current Version>-jar-with-dependencies.jar`
* Rename this file to:<br>
  `expresso.jar`
* Signing the jar:
    * Ensure you have access to the `aic-ppaml.keystore` file and associated password before running:
    * `jarsigner -tsa http://timestamp.geotrust.com/tsa -keystore aic-ppaml.keystore expresso.jar ppaml`
* On the project's [Releases Tab](https://github.com/aic-sri-international/aic-expresso/releases), update the `latest_symbolic_shell_app` release to include the most recent version of the jar.    
* Update the `expresso.jar` on the `gh-pages` branch.
