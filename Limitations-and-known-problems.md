`appmetrics-1.0.3`:
* On Node.js v4 the process may occasionally crash on the V8 ProfilerEventsProcessor thread if profiling is enabled. Affected platforms (seen so far): Linux PPC32, Linux PPC64, Linux PPC64LE and Linux x64.

`appmetrics-1.0.1` through `appmetrics-1.0.3:

* Mac OS X system CPU usage is not collected, will read 0
* Under some circumstances with io.js v2.5 on Mac OS X there is a warning printed and the command line is not collected, will read as blank