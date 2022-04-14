Currently, only process intervals from one process. We need to process intervals from multiple processes and even multiple executions.

gencallgraph.py and CallGraph.py in the main folder reads in multiple gprof files and stores and processes the data. This needs generalized.

Each interval data
- sequenceNumber (maybe)
- sampleTimestamp (end of interval)
- duration (sampleTimestamp - prev.sampleTimestamp)
- processID (rankID?)
- executionID (some identifier of the run, for multiple run data)
- flatProfile (gprof flat profile data, already subtracted?)
- callGraphProfile (this is the CallGraph object?)

To use timestamps we would have to write out the timestamp separate from gprof data, either in a separate file or in the filename. Same with executionID; we already do this for processID.

Maybe we need the following classes: __Run, Process, Interval__

We can then generate SVM data files for clustering from multi-process and multi-run data. But we would need a way to map the SVM row IDs back to their run/process owner, for data reporting purposes.

So we would need something like a Run.outputSVM(int startingRowID) and this would return an integer that is the ending row ID (or the next available ID). Same for a Process.outputSVM() method.

Then we need a new SVM Map file that maps two things: column (feature/attribute) IDs to function name/metrics, and row IDs to run/process/interval data. So maybe we need an __SVMMap__ class that holds this info, allows it to be stored and read from files, and provides lookup actions.
