[DNX](https://github.com/aspnet/dnx) is the latest (at the time of writing) way of doing ASP.NET development and there are some gotchas that users of OpenCover have come across when in this environment.

The trick (user supplied) is to use the `--lib` argument of dnx.exe e.g.

    OpenCover.Console.exe -target:"C:\<path-to-dnx>\dnx-clr-win-x86.1.0.0-beta6\bin\dnx.exe" 
        -targetargs:"--lib c:\projects\<path-to-site>\website\bin\debug\dnx451 c:\projects\<path-to-tests>\test\Website.Tests test" 
        -output:coverage.xml 
        -filter:+[Website]*



