Now using [Atlassian Bamboo](https://opencover.atlassian.net/builds/browse/OPC-OC/latest)

[OLD]
I have set up a Team City server to monitor a local git repository.

The Continuous integration server is setup to build all debug and release versions of both 32 and 64 bit builds. It is also configured to run the NUnit tests for the C# project and the gTest C++ tests; 11 tests, the results however are not shown in TeamCity.

The results are below.

[[images/TeamCity.png|TeamCity results as of 16 Apr 2011]]