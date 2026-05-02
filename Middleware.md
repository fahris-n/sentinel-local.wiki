The middleware package is responsible for three things:
- Extracting the users Bearer token, calling the appropriate validators, and checking roles
- Chaining together middlewares to be run on our handler
- Logging the appropriate information in each request

The package consists of three files, `auth-middleware.go`, `chain.go`, and `logging.go`

## auth-middleware.go
