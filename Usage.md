<p>There is only a console option which has the following options.</p>
<p><b>-?</b> - show help</p>
<p>or</p>
<p><b>-target:<i>&lt;path to target&gt;</i></b> - the target application</p>
<p>the following arguments are optional</p>
<p><b>-targetdir:<i>&lt;target directory&gt;</i></b> - the directory to execute the target application in</p>
<p><b>-targetargs:<i>&lt;target arguments&gt;</i></b> - the arguments to pass to the target application in</p>
<p><b>-register[<i>:user</i>]</b> - dynamically register the profiler, use "user" if current user does not have admin rights. Alternatively preregister the profiler using regsvr32.exe</p>
<p><b>-mergebyhash</b> - used to merge assembly results by their file hash (mainly used for MSTest users)</p>
<p><b>-output:<i>&lt;output file&gt;</i></b> - the name of the output file</p>
<p><b>-filters:<i>&lt;filters&gt;</i></b> - filters to employ to limit the scope of the coverage. Using PartCover syntax, where (+|-)[Assembly-Filter]Type-Filter <br/>i.e. <br/> <b>+[Open*]*</b> include all types in assemblies starting with Open, <br/><b>-[*]Core*</b> exclude all types in the Core namespace. If no filters supplied then use the default inclusive filter <b>+[*]*</b>. <br/>NOTE: Multiple filters can be applied by separating them with spaces.</p>
<p><b>-nodefaultfilters</b> - do not apply the default exclusion filters <b>-[System]*</b>, <b>-[System.*]*</b>, <b>-[mscorlib]*</b> and <b>-[Microsoft.VisualBasic]*</b></p>
<p>or</p>
<p>NOTE: If your argument requires spaces then use quotes i.e. -targetargs:"arg1 arg2 arg3"</p>

