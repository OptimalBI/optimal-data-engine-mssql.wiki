ODE has a set of processes for Packaging Configuration Data and migrating it to other environments.

This is a "Tight" release system - it uses the internal ODE Object Identifiers (Object keys) in order to apply Configuration to the next environment.

This means that the Environments need to have the same Object Identifiers.

For this system to work, it is not advisable to build any Configuration in Destination Environments.

All Configuration needs to be built in a Development Environment and promoted using the ODE tools.

A Typical Release Process would look like:

<a href="http://odeninja.wpengine.com/wp-content/uploads/2015/08/Release-Process.jpg"><img class="alignnone size-full wp-image-599" src="http://odeninja.wpengine.com/wp-content/uploads/2015/08/Release-Process.jpg" alt="Release Process"  /></a>


ODE Provides a number of Procedures to assist with Releasing Configuration Data.
<ol>
 	<li>Register a Release in ODE</li>
</ol>
<strong>Process:</strong> {Configuration Database}.[dv_release].[dv_release_master_insert] 

<strong>Features:</strong>
<ul>
 	<li>Provide a Release Number according to your own design;</li>
 	<li>Provide a Reference for the Release (for example to a Jira Task);</li>
 	<li>Provide a Context for the Reference (for Example "Jira").</li>
</ul>
&nbsp;

2. Build a Release

<strong>Process:</strong> {Configuration Database}.[dv_release].[dv_build_release_config]

<strong>Features:</strong>
<ul>
 	<li>For a selected Release Number, Build a set of "Merge" Statements;</li>
 	<li>These Statements are held in a Release Table, Ready to be ported to the next environment and applied.</li>
</ul>
&nbsp;

3. Export the Release to a File

<strong>Process:</strong> {Configuration Database}.[dv_release].[dv_export_release_file]

<strong>Features: </strong>
<ul>
 	<li>For a selected Release Number, Export the components of the release to a File in the Operating System.</li>
</ul>
&nbsp;

4. Import a Release File

<strong>Process:</strong> {Configuration Database}.[dv_release].[dv_import_release_file]

<strong>Features:</strong>
<ul>
 	<li>Imports a Release File into the Release Structure for a Vault.</li>
</ul>
&nbsp;

5. Apply a Release

<strong>Process:</strong> {Configuration Database}.[dv_release].[dv_apply_release_config]

<strong>Features:</strong>
<ul>
 	<li>For a Selected Release Number, applies the Release to the Environment.</li>
 	<li>Note that this process does NOT delete any Configuration from the destination database. Physical deletes need to be done manually.</li>
</ul>
&nbsp;

Check step-by-step manual on <a href="https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Do-an-Incremental-Release">how to do an incremental release here</a> and <a href="https://github.com/OptimalBI/optimal-data-engine-mssql/wiki/How-To-Do-a-Full-Release">how to do a full release here</a>.