The middleware package is responsible for three things:
- Validating the user's request by:
     * Extracting user's Bearer token
     * Validating the token using our [authentication](https://github.com/fahris-n/sentinel-local/wiki/Authentication) package
     * Checking that the user's role matches with the desired request path's `AllowedRoles` field defined in our [configuration](https://github.com/fahris-n/sentinel-local/wiki/Configuration) package

- Chaining together middlewares to be run on our handler
- Logging the appropriate information in each request

The package consists of three files, `auth-middleware.go`, `chain.go`, and `logging.go`

## auth-middleware.go
Responsible for validating user's bearer token and claims.

Contains two functions, `AuthMiddleware` and `contains`

Func signature: `AuthMiddleware(routeMap map[string]*routing.RouteEntry) func(http.Handler) http.Handler`

- This function takes a routeMap as input and returns a function that takes an `http.Handler` as input, this same function also returns a `http.Handler` object.

## chain.go
Responsible for wrapping our handler with our middleware objects in reverse order.

Contains one function, `Chain`

Func signature: `Chain(h http.Handler, m...Middleware) http.Handler`
1. Takes two inputs. Our beginning handler object, and any number of middleware objects
2. Iterates through the list of middleware objects in reverse order, and wraps our handler in each middleware object
  * ex: h = handler, m = [logging, authMiddleware]
  * After running `chain`, handler looks like this: `logging(authMiddleware(handler))`
3. Returns our fully wrapped handler object

## logging.go
Responsible for logging the HTTP method and URL path

Contains one function, `Logging`
Func signature: `Logging(next http.Handler) http.Handler`
- Logs the HTTP method and URL path before calling `next.ServeHTTP` as "started: "
- Logs the HTTP method and URL path after calling `next.ServeHTTP` as "completed: "