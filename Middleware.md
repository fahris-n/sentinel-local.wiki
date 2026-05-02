The middleware package is responsible for three things:
- Validating the user's request by:
     * Extracting user's Bearer token
     * Validating the token using our [authentication](https://github.com/fahris-n/sentinel-local/wiki/Authentication) package
     * Checking that the user's role matches with the desired request path's `AllowedRoles` field defined in our [configuration](https://github.com/fahris-n/sentinel-local/wiki/Configuration) package

- Chaining together middlewares to be run on our handler
- Logging the appropriate information in each request

The package consists of three files, `auth-middleware.go`, `chain.go`, and `logging.go`

## auth-middleware.go
