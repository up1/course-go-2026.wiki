# Workshop :: Profiling pprof (Performance profiles)

## Introduction to [pprof](https://pkg.go.dev/net/http/pprof)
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


## Example with net/http package
```
package main

import (
	"fmt"
	"log"
	"net/http"

	// This import registers pprof handlers with DefaultServeMux
	_ "net/http/pprof"
)

func main() {
	// Your application routes
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})

	// Start the server - pprof endpoints are now available at /debug/pprof/
	log.Println("Server starting on :8080")
	log.Println("pprof available at http://localhost:8080/debug/pprof/")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

Access to endpoint
* http://localhost:8080/debug/pprof/

## Example with [Gin web framework](https://gin-gonic.com/)
```
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
	// https://github.com/gin-contrib/pprof
	"github.com/gin-contrib/pprof"
)

func main() {
	// Create a Gin router with default middleware (logger and recovery)
	router := gin.Default()

	// Register pprof routes under /debug/pprof
	pprof.Register(router)

	// Define a simple GET endpoint
	router.GET("/ping", func(c *gin.Context) {
		// Return JSON response
		c.JSON(http.StatusOK, gin.H{
			"message": "pong",
		})
	})

	// Start server on port 8080 (default)
	// Server will listen on 0.0.0.0:8080 (localhost:8080 on Windows)
	router.Run()
}
```

Access to endpoint
* http://localhost:8080/debug/pprof/


## Capture Memory/Heap profiles
* Memory allocations

```
# Interactive analysis of current heap allocations
$go tool pprof http://localhost:8080/debug/pprof/heap

# Show allocations since program start (useful for finding leaks)
$go tool pprof http://localhost:8080/debug/pprof/allocs

# Download heap profile for offline analysis
$curl -o heap.prof http://localhost:8080/debug/pprof/heap
```

Heap profile types
```
# Show memory currently in use (default)
(pprof) top -inuse_space

# Show total allocations since program start
(pprof) top -alloc_space

# Show by number of objects instead of bytes
(pprof) top -inuse_objects
(pprof) top -alloc_objects
```

Example code with memory leak
```
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
	// https://github.com/gin-contrib/pprof
	"github.com/gin-contrib/pprof"
)

func main() {
	// Create a Gin router with default middleware (logger and recovery)
	router := gin.Default()

	// Register pprof routes under /debug/pprof
	pprof.Register(router)

	// Define a simple GET endpoint
	router.GET("/ping", func(c *gin.Context) {
		// Return JSON response
		c.JSON(http.StatusOK, gin.H{
			"message": "pong",
		})
	})

	// Define an endpoint that simulates a memory leak
	router.GET("/memory-leak", func(c *gin.Context) {
		MemoryLeak()
		c.JSON(http.StatusOK, gin.H{
			"message": "Simulated memory leak",
		})
	})

	// Start server on port 8080 (default)
	// Server will listen on 0.0.0.0:8080 (localhost:8080 on Windows)
	router.Run()
}

// cache to hold references to leaky slices
var cache [][]byte

func MemoryLeak() {
	// Simulate a memory leak by creating a large slice and not releasing it
	leakySlice := make([]byte, 10*1024*1024) // 10 MB
	// Add to cache to prevent garbage collection
	cache = append(cache, leakySlice)
}
```

Steps to run
```
# Start web server
$go run main.go

# Call endpoint
$curl http://localhost:8080/memory-leak

# Load testing with https://github.com/tsliwowicz/go-wrk
$go-wrk -c 10  -d 10 http://localhost:8080/memory-leak


# Show allocations since program start (useful for finding leaks)
$go tool pprof http://localhost:8080/debug/pprof/allocs

# Show top memory consumers
(pprof) top -inuse_space

Showing top 10 nodes out of 46
      flat  flat%   sum%        cum   cum%
   10240kB 69.00% 69.00%    10240kB 69.00%  main.MemoryLeak

# View source code with allocation annotations
(pprof) list main.MemoryLeak

# Visualize memory in browser
(pprof) web
```


## Capture CPU profiles
```
# Capture a 30-second CPU profile from a running server
go tool pprof http://localhost:8080/debug/pprof/profile

# Capture a custom duration profile (60 seconds)
go tool pprof http://localhost:8080/debug/pprof/profile?seconds=60

# Save profile to a file for later analysis
curl -o cpu.prof http://localhost:8080/debug/pprof/profile?seconds=30
go tool pprof cpu.prof
```

More commands
```
# Show top functions sorted by cumulative time
(pprof) top -cum

# Display source code with time annotations for a specific function
(pprof) list main.processData

# Show call graph in text format
(pprof) tree

# Filter to specific package or function
(pprof) top -cum main

# Show web visualization (opens in browser)
(pprof) web

# Generate a PDF report
(pprof) pdf > cpu_profile.pdf
```

Example code with CPU issue !!
```

```

Try with pprof
```
curl http://localhost:8080/cpu-spike

# Start with 30 seconds
go tool pprof http://localhost:8080/debug/pprof/profile

# Top
(pprof) top

Showing top 10 nodes out of 35
      flat  flat%   sum%        cum   cum%
    41.05s 48.63% 48.63%     41.76s 49.47%  main.CPUSpike (inline)

# View source code with allocation annotations
(pprof)list main.CPUSpike

# Show web visualization (opens in browser)
(pprof) web

# Generate a PDF report
(pprof) pdf > cpu_profile.pdf
```

## Capture Goroutine profiles
```
curl http://localhost:8080/goroutine

# Get human-readable goroutine dump
curl http://localhost:8080/debug/pprof/goroutine?debug=1
```

## Visualize in web
```
# Start web UI for CPU profile
go tool pprof -http=:9090 http://localhost:8080/debug/pprof/profile

# Start web UI for heap profile
go tool pprof -http=:9090 http://localhost:8080/debug/pprof/heap

# Start web UI for a saved profile
go tool pprof -http=:9090 cpu.prof
```


## Reference websites
* https://dev.to/dvorlandi/go-profilling-using-pprof-93i