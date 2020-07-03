The _molecool_ simulation engine is highly optimized for fast computation speed.  In order to facilitate performance monitoring and which parts of the codebase could benefit the most from further optimization, _molecool_ contains profiling tools for timing functions and scopes, and gathering statistics on the measured timings.  Users can utilize this functionality in either of the Debug or Release build configurations.  

## Using the profiling tools

A profiling session begins by implementing the macro
```
MC_PROFILE_BEGIN_SESSION("name", "profile_name.json");    // filepath relative to individual project directory
```
where the session is given a name and output path/file for storing the results when the session is ended.  Please use the file naming convention ```*profile_*``` to keep the output files from being tracked by _git_.  During an active session, data is collected on individual functions or scopes by implementing one of the following macros in your code:
```
MC_PROFILE_FUNCTION();     // automatically extracts containing function scope + name for reporting
MC_PROFILE_SCOPE(name);    // reporting for a scope profile uses a user-specified name
```
The profiling session is ended, and the json output file generated, when the macro
```
MC_PROFILE_END_SESSION();
```
is called.  Only one session can be active at any one time.  In the _molecool_ engine itself, there is a separate session for startup, runtime, and shutdown, with the resulting associated output files _profile_startup.json_, _profile_runtime.json_, and _profile_shutdown.json_. 

## Evaluating the results

When trace-level logging is enabled, individual timer statistics are reported in the console.  For visualization purposes, the .json profile timing files are also generated in the project directory.  These files can be visualized using Google's "tracing" program, available in the Chrome web browser by typing *chrome://tracing* in the search bar.