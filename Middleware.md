The middleware package is responsible for three things:
- Validating the user's request by:
     * First checking if the backend service requires authorization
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

- The initial part of this function (shown in the Func signature above) is ran as soon as it is called in our chaining function in our main application logic as `middleware.AuthMiddleware(routeMap)`. This allows for the immediate usage of the routeMap in the further interior functions inside the `AuthMiddleware` function. This function is ran only once.
- The second layer of this function `return func(next http.Handler) http.Handler` is ran when the handler object is wrapped in our AuthMiddleware object by `chain.go`. This gets the `next` object, our next `http.Handler` object in the chain. This function is also only ran once.
- The third layer of this function `return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request)` is ran every time there is a user request. This interior function does multiple things:
  * Checks if the request path requires authorization. If not, then `next.ServeHTTP` is called instantly
  * Extracts the user's Bearer token and uses the [authentication](https://github.com/fahris-n/sentinel-local/wiki/Authentication#jwtgo) package to validate
  * Checks for the appropriate role in the user claims
  * Calls `next.ServeHTTP` if all is valid. Returns a HTTP response (401 or 403) if not


Func signature: `Claims(roles []string, role string) bool`
- Simple helper function used inside `AuthMiddleware` to check if user's role is valid for the API's `AllowedRoles` field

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