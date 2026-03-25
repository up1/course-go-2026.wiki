# Workshop :: Profiling pprof

## Introduction to pprof
* pprof is a tool for visualization and analysis of profiling data
  * runtime/pprof: For writing profiling data to files in standalone applications
  * net/http/pprof: For exposing profiling endpoints over HTTP in web applications


## The profiling data collected by pprof helps to answer critical questions
* Which functions consume the most CPU time?
* Where is memory being allocated?
* Are there goroutine leaks?
* What's causing blocking or contention?

## List of endpoints of pprof
Endpoint | Description
-- | --
/debug/pprof/ | Index page listing available profiles
/debug/pprof/profile | CPU profile (30-second sample by default)
/debug/pprof/heap | Heap memory profile
/debug/pprof/goroutine | Goroutine stack traces
/debug/pprof/block | Block profile (requires enabling)
/debug/pprof/mutex | Mutex contention profile (requires enabling)
/debug/pprof/threadcreate | Thread creation profile
/debug/pprof/allocs | Memory allocation samples
/debug/pprof/trace | Execution trace

