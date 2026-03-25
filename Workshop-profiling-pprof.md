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


## Capture CPU profiles
