Each package in aic-expresso has its own default [configuration](https://github.com/aic-sri-international/aic-util/wiki/Configuration) settings, which can be overridden at run time.

### Grinder
The [Grinder Configuration](https://github.com/aic-sri-international/aic-expresso/blob/master/src/main/java/com/sri/ai/grinder/GrinderConfiguration.java) options are as follows:

_Note_: The following options must be set before any [Trace](https://github.com/aic-sri-international/aic-expresso/blob/master/src/main/java/com/sri/ai/grinder/helper/Trace.java) or [Justification](https://github.com/aic-sri-international/aic-expresso/blob/master/src/main/java/com/sri/ai/grinder/helper/Justification.java) calls are made in the code as they apply to the underlying [logging](http://logback.qos.ch/) system.
<table style="width:100%">
   <tbody>
   <tr>
       <td><b>Name</b></td>
       <td><b>Default</b></td>
       <td><b>Description</b></td>
   </tr>
   <tr>
       <td>trace.level</td>
       <td>trace</td>
       <td>Enabled by default, set to 'off' to disable globally.</td>
   </tr>
   <tr>
       <td>grinder.trace.in.and.out.of.atomic.rewriter.enabled</td>
       <td>false</td>
       <td>Disabled by default, set to 'true' to let atomic rewriters generate call information (i.e. input and output).</td>
   </tr>
   <tr>
       <td>grinder.trace.in.and.out.of.hierarchical.rewriter.enabled</td>
       <td>true</td>
       <td>Enabled by default, set to 'false' to stop hierarchical rewriters from generating call information (i.e. input and output).</td>
   </tr>
   <tr>
       <td>justification.level</td>
       <td>trace</td>
       <td>Enabled by default, set to 'off' to disable globally.</td>
   </tr>
   <tr>
       <td>grinder.display.tree.util.ui</td>
       <td>true</td>
       <td>Relevant appenders are configured in the logback-test.xml to output trace and justification information to a GUI during testing.</td>
   </tr>
   <tr>
       <td>grinder.wait.until.ui.closed.enabled</td>
       <td>false</td>
       <td>If the Tree Util UI is enabled, keep it open even when testing is complete. Useful to turn on if investigating a particular test case and you want to inspect the trace our justification output generated once the test has completed.</td>
   </tr>
   </tbody>
</table>
<table style="width:100%">
   <tbody>
   <tr>
       <td><b>Name</b></td>
       <td><b>Default</b></td>
       <td><b>Description</b></td>
   </tr>
   <tr>
       <td></td>
       <td></td>
       <td></td>
   </tr>
   </tbody>
</table>

### Expresso

<table style="width:100%">
   <tbody>
   <tr>
       <td><b>Name</b></td>
       <td><b>Default</b></td>
       <td><b>Description</b></td>
   </tr>
   <tr>
       <td></td>
       <td></td>
       <td></td>
   </tr>
   </tbody>
</table>