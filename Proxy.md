The proxy package is responsible for building the reverse proxy objects between the main web server and the available backend services.

The package contains one file, `reverse_proxy.go`

## reverse_proxy.go
Contains one function, `NewReverseProxy`

Func signature: `NewReverseProxy(targetRaw string, backendPath string) (*httputil.ReverseProxy, error)`
1. Parses the given URL (targetRaw) using the `Parse` func from Go's `net/url` library
2. Builds the Reverse Proxy object using the `ReverseProxy` struct from Go's `net/http/httputil` library. Uses `Rewrite` instead of deprecated `Director` to set three things:
    1. Sets the proxy target URL provided as the backendPath; ex `http://localhost:8081`
    2. Sets SetXForwarded to pass the appropriate headers
    3. Sets the Out.URL.Path to route the outbound request; ex `/register`
3. Returns the Reverse Proxy object if successful, or an error if not
