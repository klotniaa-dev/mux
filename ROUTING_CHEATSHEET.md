# Routing Cheatsheet

Quick reference for the most common `gorilla/mux` routing features.
Every snippet below maps directly to an exported API in the package.

---

## Path Variables

Use `{name}` in a path template to capture a segment. Retrieved at runtime
with `mux.Vars(request)`.

```go
r := mux.NewRouter()
r.HandleFunc("/products/{key}", ProductHandler)
r.HandleFunc("/articles/{category}/", ArticlesCategoryHandler)

// Inside the handler:
vars := mux.Vars(request)
key := vars["key"]
```

**Relevant exported APIs:** `Router.HandleFunc`, `Router.Path`, `Route.Path`, `mux.Vars`

---

## Regex-Constrained Variables

Add a colon and a regular expression after the variable name: `{name:pattern}`.
The route only matches when the variable satisfies the pattern.

```go
r := mux.NewRouter()

// "id" must be one or more digits
r.HandleFunc("/articles/{category}/{id:[0-9]+}", ArticleHandler)

// Using a non-capturing group for alternatives
r.HandleFunc("/articles/{category}/{sort:(?:asc|desc|new)}", SortHandler)
```

> **Note:** Capturing groups `(...)` will cause a panic during parsing.
> Always use non-capturing groups `(?:...)` inside variable patterns.

**Relevant exported APIs:** `Route.Path`, `Route.PathPrefix`

---

## Host Matching

Match requests against the hostname. Host templates support the same
variable syntax (with optional regex) as paths. Variables match anything
until the next dot by default.

```go
r := mux.NewRouter()

// Exact host
r.Host("www.example.com")

// Dynamic subdomain
r.Host("{subdomain}.domain.com")

// Subdomain restricted to lowercase letters
r.Host("{subdomain:[a-z]+}.domain.com")
```

Host variables are available in `mux.Vars(request)` just like path variables.

**Relevant exported APIs:** `Router.Host`, `Route.Host`

---

## Method Matching

Restrict a route to one or more HTTP methods.

```go
r := mux.NewRouter()

// Single method
r.HandleFunc("/products", CreateProduct).Methods("POST")

// Multiple methods
r.HandleFunc("/products", ListOrCreateProducts).Methods("GET", "POST")
```

Methods are normalized to uppercase internally.

**Relevant exported APIs:** `Router.Methods`, `Route.Methods`

---

## Query Matching

Match routes based on URL query parameters. Accepts key/value pairs; values
may contain variables with optional regex constraints.

```go
r := mux.NewRouter()

// Exact value match: only matches ?foo=bar
r.HandleFunc("/search", SearchHandler).Queries("foo", "bar")

// Multiple query params: matches ?foo=bar&id=<digits>
r.HandleFunc("/search", SearchHandler).Queries("foo", "bar", "id", "{id:[0-9]+}")

// Key-exists check (empty value matches any value for that key)
r.HandleFunc("/filter", FilterHandler).Queries("active", "")
```

Query variables are also available in `mux.Vars(request)`.

**Relevant exported APIs:** `Router.Queries`, `Route.Queries`

---

## Named Routes and Reverse URL Building

Name a route with `.Name()`, then build its URL with `.URL()` by passing
key/value pairs for every defined variable.

```go
r := mux.NewRouter()

r.HandleFunc("/articles/{category}/{id:[0-9]+}", ArticleHandler).
    Name("article")

// Build the full URL (path + host + query if defined)
url, err := r.Get("article").URL("category", "technology", "id", "42")
// url.Path == "/articles/technology/42"
```

### With host and query variables

```go
r := mux.NewRouter()

r.Host("{subdomain}.domain.com").
    Path("/articles/{category}/{id:[0-9]+}").
    Queries("filter", "{filter}").
    HandlerFunc(ArticleHandler).
    Name("article")

url, err := r.Get("article").URL(
    "subdomain", "news",
    "category", "technology",
    "id", "42",
    "filter", "gorilla",
)
// url.String() == "http://news.domain.com/articles/technology/42?filter=gorilla"
```

### Building only host or path

```go
host, err := r.Get("article").URLHost("subdomain", "news")
// host.String() == "http://news.domain.com/"

path, err := r.Get("article").URLPath("category", "technology", "id", "42")
// path.Path == "/articles/technology/42"
```

**Relevant exported APIs:** `Route.Name`, `Router.Get`, `Route.URL`, `Route.URLHost`, `Route.URLPath`

---

## Combining Matchers

All matchers on a single route must match for the route to be selected.
Chain them fluently:

```go
r := mux.NewRouter()

r.HandleFunc("/products", ProductsHandler).
    Host("www.example.com").
    Methods("GET").
    Schemes("http")
```

**Relevant exported APIs:** `Route.Host`, `Route.Methods`, `Route.Schemes`, `Route.Headers`, `Route.Queries`

---

## Quick API Index

| Goal | Router shortcut | Route method |
|------|----------------|--------------|
| Match path | `Router.Path(tpl)` | `Route.Path(tpl)` |
| Match path prefix | `Router.PathPrefix(tpl)` | `Route.PathPrefix(tpl)` |
| Match host | `Router.Host(tpl)` | `Route.Host(tpl)` |
| Match methods | `Router.Methods(m...)` | `Route.Methods(m...)` |
| Match query params | `Router.Queries(pairs...)` | `Route.Queries(pairs...)` |
| Match headers | `Router.Headers(pairs...)` | `Route.Headers(pairs...)` |
| Match scheme | `Router.Schemes(s...)` | `Route.Schemes(s...)` |
| Name a route | `Router.Name(name)` | `Route.Name(name)` |
| Build URL | - | `Route.URL(pairs...)` |
| Retrieve variables | `mux.Vars(r)` | - |
| Get current route | `mux.CurrentRoute(r)` | - |
