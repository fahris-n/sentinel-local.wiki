The authentication package is responsible for authenticating the JWT (json web token) provided as the user's Bearer token in every request.

The package consists of two files, `claims.go` and `jwt.go`

### claims.go
-------------
Responsible for building our custom `Claims` struct. 

The `Claims` struct currently stores three values:
- The `UserID` string
- The `Role` string
- The `jwt.RegisteredClaims`

`UserID` and `Role` are custom public claims and `jwt.RegisteredClaims` are the standard claims defined by the [JWT specification](https://datatracker.ietf.org/doc/html/rfc7519#section-4) 

### jwt.go
----------
Responsible for validating JWT token passed in user request. Contains one function, `ValidateJWT`.

`ValidateJWT` takes a tokenString as input and returns a pointer to our Claims struct and an error. The function grabs the secret key defined in a private `.env` file, and uses Go's `golang-jwt/jwt/v5` library to call the `jwt.ParseWithClaims` func 

