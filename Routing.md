The routing package is responsible for building the struct used to store each backend's individual ReverseProxy object, as well as the backend's RequiresAuth, AllowedRoles, MaxTokens, and RefillRate variables configured in the `config.yaml` file.

The package consists of one file, `route.go`

## route.go
Responsible for building the `RouteEntry` struct.

`RouteEntry` contains multiple variables:
- `Proxy` : the `ReverseProxy` object for a specific backend
- `RequiresAuth` : the backend's pre-configured `RequiresAuth` bool read from `config.yaml`
- `AllowedRoles` : the backend's pre-configured `AllowedRoles` slice representing valid user types read from `config.yaml`
- `MaxTokens` : the backend's pre-configured `MaxTokens` integer read from `config.yaml`
- `RefillRate` : the backend's pre-configured `RefillRate` integer read from `config.yaml`

### How `RouteEntry` is built
1. The [Configuration package](https://github.com/fahris-n/sentinel-local/wiki/Configuration) builds the appropriate structs for each defined route in `config.yaml`
2. For each route in `Config`, the appropriate `ReverseProxy` is built, and the RequiresAuth, AllowedRoles, MaxTokens, and RefillRate variables are extracted.

3. These are used to build each `RouteEntry`, which is placed in a `routeMap` in our main application logic mapping the routes path to its corresponding `RouteEntry` struct.

### Why `RouteEntry` is built
The [Middleware package](https://github.com/fahris-n/sentinel-local/wiki/Middleware) needs to have access to the backend services' variables such as RequiresAuth, AllowedRoles, etc for validation. `RouteEntry` was built as an intermediary struct to expose these variables for use.
