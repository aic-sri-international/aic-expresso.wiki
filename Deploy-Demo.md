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
    * Create the keystore (from the command line):
        * `keytool -genkey -keystore c:/temp/aicexpresso.keystore -alias aicexpresso`
        * `> Enter keystore password: <Enter an appropriate password>`
        * `> Re-enter new password: <Same password>`
        * `> What is your first and last name?`
            * `[Unknown]: <Your Name>`
        * `> What is the name of your organizational unit?`
            * `[Unknown]: AIC-Expresso Open Source Project`
        * `> What is the name of your organization?`
            * `[Unknown]: AIC-Expresso Open Source Project`
        * `> What is the name of your City or Locality?`
            * `[Unknown]: Menlo Park`
        * `> What is the name of your State or Province?`
            * `[Unknown]: California`
        * `> What is the two-letter country code for this unit?`
            * `[Unknown]: US`
        * `> ...`
           * `[no]: yes`
    * Sign the Jar: 
        * `jarsigner -keystore c:/temp/aicexpresso.keystore aic-expresso-demo-app.jar aicexpresso`
* On the project's [Releases Tab](https://github.com/aic-sri-international/aic-expresso/releases), `Draft a new release` and include the signed jar as a binary. Tag the release as `<yyyymmdd>_latest_symbolic_shell_app`. 
* Remove any old releases.       
* Update the `aic-expresso-demo-app.jar` on the `gh-pages` branch.