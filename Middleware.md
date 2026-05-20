The middleware package is responsible for:
- Chaining together middlewares to be run on our handler
- Logging the appropriate information in each request
- Running the `auth-middleware` for JWT validation
- Running the `rate-middleware` for API rate limiting

The package consists of four files `chain.go`, `logging.go`, `auth-middleware.go`, and `rate-middleware.go`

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
Responsible for logging the HTTP method, URL path, status code, and elapsed time of each request.

Contains one struct: `StatusRecorder`.
StatusRecorder is a custom struct that wraps the http.ResponseWriter to capture the status header

Contains two functions, `WriteHeader` and `Logging`

Func signature: `(rec *StatusRecorder) WriteHeader(code int)`
- Stores the passed code as status 
- Updates the header with the passed code

Func signature: `Logging(next http.Handler) http.Handler`
- Calculates the elapsed time of the request
- Logs the request method and URL path as `started: ...`
- Uses the StatusRecorder to grab the status header (defaults to 200)
- Serves the HTTP
- Logs the completed request method, URL path, status, and elapsed time as `completed: ...`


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


Func signature: `contains(roles []string, role string) bool`
- Simple helper function used inside `AuthMiddleware` to check if user's role is valid for the API's `AllowedRoles` field


## rate-middleware.go
Responsible for enforcing rate limits per IP address.

Contains one function, `RateLimitMiddleware`

Func signature: `RateLimitMiddleware(limiter *ratelimit.Limiter, routeMap map[string]*routing.RouteEntry) func(http.Handler) http.Handler`

- This function operates very similar to the above function `AuthMiddleware` and follows the same "nested functions" logic. The first, shown in the func signature above, grabs a Limiter object from the [ratelimit](https://github.com/fahris-n/sentinel-local/wiki/RateLimit) package and a routeMap and is ran immediately in our chaining logic, allowing for the nested functions to have access to these variables. 
- The second nested function `return func(next http.Handler) http.Handler` grabs the next handler in the chain. This function is also only ran once.
- The third function `return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request)` is ran every time there is a user request to a particular service. This function is responsible for multiple things:

    * Grabbing the requests route as well as the IP address of the user
    * Calling the Limiter's `Allow` function. This function is used to decide whether or not the user has the appropriate amount of tokens to burn to make the particular request
    * Calls `http.ServeHTTP` if successful, or returns errors if not

Possible Errors:
- Returns an "Internal Server Error" if the Redis database connection can not be made
- Returns a "Too Many Requests" error if the `Allow` function returns false, signaling the the user that they did not have sufficient tokens to make that request to that particular service
