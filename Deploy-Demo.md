## Introduction
Currently, there is a single Demo Application:<br>
`com.sri.ai.grinder.sgdpll.application.SymbolicShell`<br>
that can be launched via an executable jar file. 

## Details
To update the demo the following steps need to be performed:<br>
* Ensure the latest version of [aic-util](https://github.com/aic-sri-international/aic-util/wiki/Creating-A-Release) has been properly deployed/released before attempting to package up the demo.
* From a clean aic-expresso workspace, with no test failures, run the command:<br>
  `mvn package -DskipTests=true -DskipUnitTests=true`
* This will create a file named (in the `<workspace>/target` directory):<br>
  `aic-expresso-<Current Version>-jar-with-dependencies.jar`
* Rename this file to:<br>
  `aic-expresso-demo-app.jar`
* Signing the jar:
    * Ensure you have access to the `aic-ppaml.keystore` file and associated password before running:
    * `jarsigner -tsa http://timestamp.geotrust.com/tsa -keystore aic-ppaml.keystore aic-expresso-demo-app.jar ppaml`
* On the project's [Releases Tab](https://github.com/aic-sri-international/aic-expresso/releases), `Draft a new release` and include the signed jar as a binary. Tag the release as `<yyyymmdd>_latest_symbolic_shell_app`. 
* Remove any old releases.       
* Update the `aic-expresso-demo-app.jar` on the `gh-pages` branch.