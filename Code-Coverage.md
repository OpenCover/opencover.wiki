<pre>"Testing shows the presence, not the absence of bugs" - [[Dijkstra|http://en.wikiquote.org/wiki/Edsger_W._Dijkstra]]</pre>
## Code Coverage
There are many different coverage metrics and different coverage tool offerings have a tendency to cover overlapping metrics. A good analysis of different metrics can be found [[here|http://www.bullseye.com/paper.html]] for anyone interested in the subject.

The metrics that OpenCover is looking to address in the near future are
1) Statement Coverage i.e. what lines have been covered.
2) Method Coverage i.e. what methods have been covered.
3) Branch Coverage i.e. which branches were taken. This is related to [[cyclometric complexity|http://en.wikipedia.org/wiki/Cyclomatic_complexity]]

### Statement Coverage (Implemented)
OpenCover uses the PDB files determine which lines of code are associated with each line of source code and then instruments each sequence point to record the hit.

### Method Coverage (Not Implemented)
This will require just instrumenting the first instruction to record a hit. This will be useful for recording visits to those "auto" imlemented methods that have no source code i.e. constructors and "auto" properties. This coverage can be gathered without any need to access PDB files and has the least performance impact.

### Branch Coverage (Not Implemented)
Will involve analysing the branches or IL to determine where to instrument the code, this would not require access to the PDBs. Alternatively OpenCover currently records the order of that the sequence points were visited so the branch analysis could be determined statically after an anlysis run.
 



