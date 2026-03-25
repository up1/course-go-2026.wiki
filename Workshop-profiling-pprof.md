# Workshop :: Profiling pprof

## Introduction tp pprof
* pprof is a tool for visualization and analysis of profiling data
  * runtime/pprof: For writing profiling data to files in standalone applications
  * net/http/pprof: For exposing profiling endpoints over HTTP in web applications


## The profiling data collected by pprof helps to answer critical questions
* Which functions consume the most CPU time?
* Where is memory being allocated?
* Are there goroutine leaks?
* What's causing blocking or contention?