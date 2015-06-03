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
       <td>grinder.cardinalilty.assume.domains.always.large</td>
       <td>false</td>
       <td>Used to determine if the cardinality computation logic makes the assumption that the domain size of all logical variables is always greater than the number of constants present in the model.
</td>
   </tr>
   <tr>
       <td>grinder.complete.simplify.use.sat.solver</td>
       <td>true</td>
       <td>Determine if an underlying SAT Solver is used for tautology and contradiction testing.</td>
   </tr>
   <tr>
       <td>grinder.default.sat.solver.class</td>
       <td>SAT4JSolver.class.getName()</td>
       <td>The default SAT Solver class to instantiate.</td>
   </tr>
   <tr>
       <td>grinder.replace.variable.by.constant.it.is.bound.to</td>
       <td>true</td>
       <td>Used by the Incomplete Linear Implied Certainty atomic rewriter (used in R_normalize) to determine if it should replace logical variables with the value it is bound to in a particular execution context (e.g. if X = ann then hello(X) else goodbye(), would change hello(X) to hello(ann)).</td>
   </tr>
   <tr>
       <td>Used by the Incomplete Linear Implied Certainty atomic rewriter (used in R_normalize) to determine if it should replace logical variables with the value it is bound to in a particular execution context (e.g. if X = ann then hello(X) else goodbye(), would change hello(X) to hello(ann)).</td>
       <td>100</td>
       <td>The maximum size allowed for a rewrite dead ends cache. Used by Total Rewriter.</td>
   </tr>
   <tr>
       <td>grinder.rewrite.dead.ends.cache.garbage.collection.period</td>
       <td>No Collection</td>
       <td>The period, in number of entries, to run garbage collection on the dead ends cache (defaults to no collection, i.e. -1).</td>
   </tr>
   <tr>
       <td>grinder.rewriting.process.cache.maximum.size</td>
       <td>100</td>
       <td>The maximum size allowed for a Rewriting Processes rewrite cache. This is used to reuse the output of previous rewrites.</td>
   </tr>
   <tr>
       <td>grinder.rewriting.process.cache.garbage.collection.period</td>
       <td>No Collection</td>
       <td>The period, in number of entries, to run garbage collection on the rewriting process's cache (defaults to no collection, i.e. -1).</td>
   </tr>
   <tr>
       <td>grinder.rewriting.filter.out.logging.by.rewriters.named</td>
       <td>Empty String</td>
       <td>Filter out the trace and justification output for the rewriters listed in a colon separated String of named rewriters. Note: Often set in the appropriate aic-smf configuration file (e.g. aic-smf-configu-test.xml or aic-smf-configu.xml).</td>
   </tr>
   <tr>
       <td>grinder.demo.ui.default.look.and.feel</td>
       <td>Nimbus</td>
       <td>The Java Swing default look and feel to set Demo GUI applications to.</td>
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