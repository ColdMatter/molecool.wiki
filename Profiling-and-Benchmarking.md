The _molecool_ simulation engine is highly optimized for fast computation speed.  In order to facilitate performance monitoring and which parts of the codebase could benefit the most from further optimization, _molecool_ contains profiling tools for timing functions and scopes, and gathering statistics on the measured timings.  Users can utilize this functionality in either of the Debug or Release build configurations by implementing any of the following macros:
```
MC_PROFILE_FUNCTION();     // automatically extracts containing function scope + name for reporting
MC_PROFILE_SCOPE(name);    // reporting for a scope profile uses a user-specified name
```

When trace-level logging is enabled, individual timer statistics are reported in the console.  For visualization purposes, .json profile timing files are also generated in the project directory.  These files can be visualized using Google's "tracing" program, available in the Chrome web browser by typing *chrome://tracing* in the search bar.