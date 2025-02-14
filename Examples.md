Simple example on how to start muxify'ing some mux'es. Copy into `main.go` file and run `go run main.go`.

```go
package main

import (
	"context"
	"log"
	"net/http"
	"strings"

	"github.com/42LM/muxify"
)

func main() {
	mux := muxify.NewMux()
	// Use a custom not found handler or the default one
	// mux.Handle("/", http.NotFoundHandler())
	mux.HandleFunc("/", notFoundHandler)
	mux.Use(corsMiddleware)

	// Preflight requests (Possible CORS preflight handling)
	for _, pattern := range []string{"/accounts/{account_id}", "/"} {
		mux.HandleFunc("OPTIONS "+pattern, func(w http.ResponseWriter, r *http.Request) {
			log.Printf("URL.Path: %v\n", r.URL.Path)
			log.Printf("Context.Value: %v\n", r.Context().Value(contextKeyAccount))
			w.WriteHeader(http.StatusNoContent)
		})
	}

	subMux1 := mux.Subrouter().Prefix("/accounts/{account_id}")
	subMux1.HandleFunc("GET /hello/{name}", greet)

	subMux2 := mux.Subrouter()
	subMux2.Prefix("/v1")
	subMux2.HandleFunc("GET /foo", fooHandler)

	subMux3 := subMux2.Subrouter()
	subMux3.Prefix("admin")
	subMux3.Use(adminMiddleware)
	subMux3.HandleFunc("GET /bar", barHandler)

	mux.PrintRegisteredPatterns()

	// s := http.Server{
	// 	Addr:    ":8080",
	// 	Handler: mux,
	// }
	// err := s.ListenAndServe()
	err := http.ListenAndServe(":8080", mux)
	if err != nil {
		log.Fatalf("internal server error: %v", err)
	}
}

func notFoundHandler(w http.ResponseWriter, r *http.Request) {
	w.WriteHeader(http.StatusNotFound)
	_, _ = w.Write([]byte("not found"))
}

func fooHandler(w http.ResponseWriter, r *http.Request) {
	_, _ = w.Write([]byte("foo"))
}

func barHandler(w http.ResponseWriter, r *http.Request) {
	_, _ = w.Write([]byte("bar"))
}

func greet(w http.ResponseWriter, r *http.Request) {
	name := r.PathValue("name")
	_, _ = w.Write([]byte("Hello " + name))
}

type contextKey int

const (
	contextKeyAccount contextKey = iota
)

func corsMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		ctx := r.Context()
		log.Printf("Request URL.Path: %v\n", r.URL.Path)

		var accountID string
		if r.Method == http.MethodOptions {
			path := strings.Split(r.URL.Path, "/")
			for i, v := range path {
				if v == "accounts" {
					if i+1 < len(path) {
						accountID = path[i+1]
						ctx = context.WithValue(ctx, contextKeyAccount, accountID)
						next.ServeHTTP(w, r.WithContext(ctx))
					}
				}
			}
		} else {
			next.ServeHTTP(w, r)
		}

		// ...
	})
}

func adminMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		usr, _, ok := r.BasicAuth()
		if !ok {
			w.WriteHeader(http.StatusUnauthorized)
			_, _ = w.Write([]byte("⚠️ RESTRICTED AREA"))
			return
		}
		if usr == "007" {
			next.ServeHTTP(w, r)
		} else {
			w.WriteHeader(http.StatusUnauthorized)
			_, _ = w.Write([]byte("🚨 WRONG AGENT"))
			return
		}
	})
}
```

The example prints the registered routes once executed:
```sh
* Registered patterns: ***********************************************
/
OPTIONS /accounts/{account_id}
OPTIONS /
GET /accounts/{account_id}/hello/{name}
GET /v1/foo
GET /v1/admin/bar
**********************************************************************
```

For convenience some ready to copy curl examples

greet
```sh
curl localhost:8080/accounts/123/hello/flash
```

foo
```sh
curl localhost:8080/v1/foo
```

bar
```sh
curl localhost:8080/v1/admin/bar -u 007:
```

no content
```sh
curl -X OPTIONS localhost:8080/foobar
```

not found
```sh
curl localhost:8080/a
```