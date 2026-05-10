The configuration package is responsible for two things:
- Reading of the `config.yaml` file
- Defining the `RouteConfig` and `Config` structs that represent the YAML data in Go, which are then used by `main` to build the route map and reverse proxies

The package consists of one file `config.go`


## config.go
The `RouteConfig` struct is responsible for storing data read from the YAML file.
The API path, backend address, backend API path, requires auth, allowed roles, max tokens, and refill rate fields are all populated here.

The `Config` struct contains one thing, a slice of RouteConfig structs.

The `LoadConfig(path string) (Config, error)` function attempts to open and parse the yaml file. If the file cannot be opened or the file cannot be parsed then the function returns an error. On success, the function returns the appropriately built `Config` struct.

