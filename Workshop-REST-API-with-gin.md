# Workshop REST API with gin
* [Gin web framework](https://gin-gonic.com/)
* Prometheus
* Testing

## 1. Create project
```
$go mod init api
```

## 2. Create file `cmd/main.go`
```
package main

import (
	"api"
	"log"

	"github.com/gin-gonic/gin"
	ginprometheus "github.com/zsais/go-gin-prometheus"
)

func main() {
	// Create a Gin router with default middleware (logger and recovery)
	r := gin.Default()

	// NewWithConfig is the recommended way to initialize the middleware
	p := ginprometheus.NewWithConfig(ginprometheus.Config{
		Subsystem: "gin",
	})
	p.Use(r)

	data := "hello"

	// Define a simple GET endpoint
	r.GET("/ping", api.PingHandler(data))

	env := api.NewEnv(data)
	r.GET("/ping2", env.Ping2Handler)
	if err := r.Run(); err != nil {
		log.Fatalf("failed to run server: %v", err)
	}
}
```

## 3. Create file `ping.go`
* PingHandler
* Ping2Handler

```
package api

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

type env struct {
	data string
}

func NewEnv(data string) *env {
	return &env{data: data}
}

func (e *env) Ping2Handler(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{
		"message": e.data,
	})
}

func PingHandler(data string) gin.HandlerFunc {
	return func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"message": data,
		})
	}
}
```

## 4. Run
```
$go mod tidy
$go fmt

$go run cmd/main.go
```

Testing URLs
* curl http://localhost:8080/ping
* curl http://localhost:8080/ping2

## 5. API Testing with Go and Gin
* [net/httptest](https://pkg.go.dev/net/http/httptest)
* [Gin testing](https://gin-gonic.com/en/docs/testing/)

Create file `ping_integration_test.go`
```
//go:build integration

package api_test

import (
	"api"
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/gin-gonic/gin"
)

func TestPingHandler(t *testing.T) {
	// Create a test router
	gin.SetMode(gin.TestMode)
	router := gin.New()

	// Define the data to be used in the handler
	data := "hello test"

	// Register the PingHandler with the test router
	router.GET("/ping", api.PingHandler(data))

	// Create a test HTTP request to the /ping endpoint
	req, err := http.NewRequest("GET", "/ping", nil)
	if err != nil {
		t.Fatalf("could not create request: %v", err)
	}

	// Create a ResponseRecorder to capture the response
	w := httptest.NewRecorder()

	// Serve the HTTP request
	router.ServeHTTP(w, req)

	// Check if the status code is 200 OK
	if w.Code != http.StatusOK {
		t.Errorf("expected status 200 OK, got %d", w.Code)
	}

	// Check if the response body is json with the expected message
	expectedBody := `{"message":"hello test2"}`
	if w.Body.String() != expectedBody {
		t.Errorf("expected body %s, got %s", expectedBody, w.Body.String())
	}
}
```

Run test
```
# Run test
$go test ./... -v

# Run integration test
$go test -tags=integration ./... -v
```

## 6. Working with database
* SQLite

Create file `database/db.go`
```
package database

import (
	"database/sql"
	"fmt"

	_ "github.com/mattn/go-sqlite3"
)

func NewDB(dataSourceName string) (*sql.DB, error) {
	db, err := sql.Open("sqlite3", dataSourceName)
	if err != nil {
		return nil, fmt.Errorf("failed to open database: %w", err)
	}

	if err := db.Ping(); err != nil {
		return nil, fmt.Errorf("failed to ping database: %w", err)
	}

	if err := createTables(db); err != nil {
		return nil, fmt.Errorf("failed to create tables: %w", err)
	}

	return db, nil
}

func createTables(db *sql.DB) error {
	query := `
	CREATE TABLE IF NOT EXISTS products (
		id INTEGER PRIMARY KEY AUTOINCREMENT,
		name TEXT NOT NULL UNIQUE,
		price REAL NOT NULL,
		description TEXT NOT NULL
	);`

	_, err := db.Exec(query)
	return err
}
```

Create database connection in file `main.go`
```
dbPath := os.Getenv("DB_PATH")
if dbPath == "" {
	dbPath = "products.db"
}

db, err := database.NewDB(dbPath)
if err != nil {
	log.Fatalf("Failed to initialize database: %v", err)
}
defer db.Close()
```

Manage data in database
```
============== Model ===============
package models

type Product struct {
	ID          int64   `json:"id"`
	Name        string  `json:"name" binding:"required"`
	Price       float64 `json:"price" binding:"required,gt=0"`
	Description string  `json:"description" binding:"required"`
}

=============== Repository ==============
import (
	"database/sql"
	"errors"

	"api/product/models"
)

var ErrDuplicateProduct = errors.New("product with the same name already exists")

type ProductRepository interface {
	Create(product models.Product) (models.Product, error)
	GetByID(id int64) (models.Product, error)
}

type productRepository struct {
	db *sql.DB
}

func NewProductRepository(db *sql.DB) ProductRepository {
	return &productRepository{db: db}
}

func (r *productRepository) Create(product models.Product) (models.Product, error) {
	result, err := r.db.Exec(
		"INSERT INTO products (name, price, description) VALUES (?, ?, ?)",
		product.Name, product.Price, product.Description,
	)
	if err != nil {
		if isUniqueConstraintError(err) {
			return models.Product{}, ErrDuplicateProduct
		}
		return models.Product{}, err
	}

	id, err := result.LastInsertId()
	if err != nil {
		return models.Product{}, err
	}

	product.ID = id
	return product, nil
}

func (r *productRepository) GetByID(id int64) (models.Product, error) {
	var product models.Product
	err := r.db.QueryRow(
		"SELECT id, name, price, description FROM products WHERE id = ?", id,
	).Scan(&product.ID, &product.Name, &product.Price, &product.Description)

	if err != nil {
		if errors.Is(err, sql.ErrNoRows) {
			return models.Product{}, sql.ErrNoRows
		}
		return models.Product{}, err
	}

	return product, nil
}

func isUniqueConstraintError(err error) bool {
	return err.Error() == "UNIQUE constraint failed: products.name"
}
```

## 7. Testing with SQLite
```

# Initial In-memory database
db, err := database.NewDB(":memory:")
if err != nil {
	t.Fatalf("Failed to initialize database: %v", err)
}
t.Cleanup(func() { db.Close() })

```



