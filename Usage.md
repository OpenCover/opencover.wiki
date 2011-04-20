<p>Currently there are no binary deployables (don't worry they are on the to do list) so you will be required to build the code.</p>
<p>There is only a console option which has the following options.</p>
<p><b>-?</b> - show help</p>
<p>or</p>
<p><b>-target:<i>&lt;path to target&gt;</i></b> - the target application</p>
<p>the following arguments are optional</p>
<p><b>-targetdir:<i>&lt;target directory&gt;</i></b> - the directory to execute the target application in</p>
<p><b>-targetargs:<i>&lt;target arguments&gt;</i></b> - the arguments to pass to the target application in</p>
<p><b>-port:<i>&lt;port number&gt;</i></b> - the port number to use for TCP/IP communications default is 47806</p>
<p><b>-register[<i>:user</i>]</b> - dynamically register the profiler, use "user" if current user does not have admin rights. Alternatively preregister the profiler using regsvr32.exe</p>
<p><b>-arch:<i>32|64</i></b> - if target application is not 32bit only use the -arch:64 switch; default is -arch:32</p>
<p><b>-output:<i>&lt;output file&gt;</i></b> - the name of the output file</p>
<p><b>-type:<i>Sequence,Method,Branch</i></b> - the type of coverage. NOTE: Only Sequence is supported.</p>
<p><b>-filters:<i>&lt;filters&gt;</i></b> - filters to employ to limit the scope of the coverage. Using PartCover syntax, where (+|-)[Assembly-Filter]Type-Filter <br/>i.e. <b>+[Open*]*</b> include all types in assemblies starting with Open, <br/><b>-[*]Core*</b> exclude all types in the Core namespace. If no filters supplied then use the default inclusive filter <b>+[*]*</b>. <br/>Multiple filters can be applied by separating them with spaces.</p>
<p><b>-nodefaultfilters</b> - do not apply the default exclusion filters <b>-[System*]*</b>, <b>-[Microsoft*]*</b></p>
<p>or</p>
<p><b>-host:<i>&lt;time in seconds&gt;</i></b> - this is used to help extract the WSDL information when developing</p>

