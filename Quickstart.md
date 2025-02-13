Create muxify mux
```go
mux := muxify.NewMux()
```

Create a subrouter with prefix and middleware
```go
subMux := mux.Subrouter()
subMux.Use(Middleware1, Middleware2)
subMux.Prefix("/v1")
subMux.HandleFunc("GET /topic/{id}", func(w http.ResponseWriter, r *http.Request) { w.Write([]byte("topic")) })
```
you can also use chaining
```go
subMux := mux.Prefix("v1").Use(Middleware1, Middleware2).Subrouter()
subMux.Handle("GET /topic/{id}", topicHandler)
```

Create a not found handler
```go
mux.Handle("/", notFoundHandler)
```

Preflight request handling
```go
for _, pattern := range []string{"/accounts/{account_id}", "/"} {
	mux.HandleFunc("OPTIONS "+pattern, func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusNoContent)
	})
}
```
> [!TIP]
> If you need to obtain a path parameter in routes that match the root pattern `"/"`, than you need to handle that in a separate middleware (cors?)
> ```go
> var accountID string
> if r.Method == http.MethodOptions {
> 	path := strings.Split(r.URL.Path, "/")
> 	for i, v := range path {
> 		if v == "accounts" {
> 			if i+1 < len(path) {
> 				accountID = path[i+1]
> 			}
> 		}
> 	}
> } else {
> 	accountID = r.PathValue("account_id")
> }
> ```