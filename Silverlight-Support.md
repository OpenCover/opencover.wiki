Silverlight has been supported for a while but constant changes to IE make it hard to support or integrate.

For those of you wishing to try this out here are a few tips that might help you.

1. Make sure you are running OpenCover from a command prompt with elevated permissions i.e. Administrator mode.
     I have found that the profiler does not load otherwise.
2. Use the _-targetdir_ option to point to the folder containing the PDB files.
     A XAP file does not contain PDB files (AFAIK) and OpenCover needs these files in order to know where to add coverage information.
    
    Example:
````
    OpenCover.Console.exe 
      -register:user 
      -targetdir:"P:\projects\throwaway\SampleSilverlight\SampleSilverlight\Bin\Debug" 
      -target:"C:\Program Files (x86)\Internet Explorer\iexplore.exe" 
      -targetargs:"http://localhost:4128/SampleSilverlightTestPage.aspx"
````
3. If you have IE10 installed then you may need to use an alternate browser (I use [FireFox](http://www.mozilla.org/en-US/firefox/new/) for this purpose on Windows8) when trying to integrate OpenCover with your Silverlight Application e.g. if you are using a [unit testing framework](http://www.nuget.org/packages/Silverlight.UnitTest/) that runs as a silverlight application.