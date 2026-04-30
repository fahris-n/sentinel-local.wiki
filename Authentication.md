The authentication package is responsible for authenticating the JWT (json web token) provided as the user's Bearer token in every request.

The package consists of two files, `claims.go` and `jwt.go`

## claims.go
Responsible for building our custom `Claims` struct. 

The `Claims` struct stores three values:
- The `UserID` string
- The `Role` string
- The `jwt.RegisteredClaims`

`UserID` and `Role` are custom public claims and `jwt.RegisteredClaims` are the standard claims defined by the [JWT specification](https://datatracker.ietf.org/doc/html/rfc7519#section-4) 

## jwt.go
Responsible for validating JWT token passed in user request. 

Contains one function, `ValidateJWT`.

Func signature: `ValidateJWT(tokenString string) (*Claims, error)`

1. Grabs the secret key from private `.env`
2. Parses and verifies the token using `jwt.ParseWithClaims`
3. Extracts the custom claims from the verified token
4. Returns the claims if valid, or an error if not

- Uses Go's `golang-jwt/jwt/v5` library to call the `jwt.ParseWithClaims` [function](https://pkg.go.dev/github.com/golang-jwt/jwt/v5#Parser.ParseWithClaims).

Func signature: `jwt.ParseWithClaims(tokenString string, claims Claims, keyFunc keyFunc) (*Token, error)`

- This function parses, validates, and verifies the tokenString. Passes `&Claims{}` so the parser uses the custom claims struct rather than the default.
- `jwt.ParseWithClaims` also takes a custom keyFunc function that returns a byte slice containing the secret key. This function is called internally by `jwt.ParseWithClaims`, where it passes the `*jwt.Token` to keyFunc

