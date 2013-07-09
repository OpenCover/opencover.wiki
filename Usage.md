<p>NOTE: When you install OpenCover, either by MSI, NuGet package or ZIP file, there is supplied documentation that is much richer than the wiki pages.</p> 
<p>There is only a console option which has the following options.</p>
<p><b>-?</b> - show help</p>
<p>or</p>
<p><b>-target:<i>&lt;path to target&gt;</i></b> - the target application</p>
<p>the following arguments are optional</p>
<p><b>-targetdir:<i>&lt;target directory&gt;</i></b> - the directory to execute the target application in</p>
<p><b>-targetargs:<i>&lt;target arguments&gt;</i></b> - the arguments to pass to the target application in</p>
<p><b>-register[<i>:user</i>]</b> - dynamically register the profiler, use "user" if current user does not have admin rights. Alternatively preregister the profiler using regsvr32.exe</p>
<p><b>-oldStyle</b> - <i>ONLY</i> use this option if you are encountering MissingMethodExceptionException like errors when the code is run under OpenCover. The issue could be down to <i>ngen /Profile</i> of the mscorlib which then interferes with the instrumentation.</p> 
<p><b>-mergebyhash</b> - used to merge assembly results by their file hash (mainly used for MSTest users)</p>
<p><b>-output:<i>&lt;output file&gt;</i></b> - the name of the output file</p>
<p><b>-filter:<i>&lt;filters&gt;</i></b> - filters to employ to limit the scope of the coverage. Using PartCover syntax, where (+|-)[Assembly-Filter]Type-Filter <br/>i.e. <br/> <b>+[Open*]*</b> include all types in assemblies starting with Open, <br/><b>-[*]Core.*</b> exclude all types in the Core namespace regardless of the assembly. If no filters are supplied then the default inclusive filter <b>+[*]*</b> is applied automatically. <br/>NOTE: Multiple filters can be applied by separating them with spaces and enclosing them with quotes i.e. <b>-filter:"+[*]* -[A*]Name.*"</b> .<br/>NOTE: Exclusion filters take precedence over inclusion filters.</p>
<p><b>-nodefaultfilters</b> - do not apply the default exclusion filters <b>-[System]*</b>, <b>-[System.*]*</b>, <b>-[mscorlib]*</b> and <b>-[Microsoft.VisualBasic]*</b></p>
<p><b>-returntargetcode</b> - set the DOS errorlevel to the errrorlevel returned by <b>-target</b>.
<p>Finally the following notes apply to all arguments that may have spaces.<br/>
NOTE: If your argument requires spaces then use quotes i.e. <b>-targetargs:"arg1 arg2 arg3"</b><br/>
NOTE: If your argument needs to escape quotes i.e. to pass arguments with spaces to that target process then you can use \" <br/> i.e. <b>-targetargs:"\"c:\program files\" xyz"</b><br/>
NOTE: When using PowerShell and your argument requires spaces then the quotes must be before the argument name i.e. <b>"-targetargs:arg1 arg2 arg3"</b>. Interestingly this format can be used for a command file as well.<br/>
NOTE: If you are using NUNit to run your tests, NUnit is your target application. The dll that contains the unit tests fro the Application Under Test (AUT) goes in the targetargs argument because NUnit is responsible for running it. Example: <b>OpenCover.Console.exe -target:"C:\Program Files (x86)\NUnit 2.6\bin\nunit-console.exe" -targetargs:"/nologo /noshadow C:\AUT\Ihavethetests.dll" - filter:"+[*]* -[Ihavethetests*]*" -register:user</b></p>
