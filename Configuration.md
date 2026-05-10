The configuration package is responsible for:
- Defining the appropriate configuration structs
- Loading the `config.yaml` file into the structs
- Validating the `config.yaml` file for any potential errors

The package consists of one file `config.go`

## config.go
The `RouteConfig` struct is responsible for storing data read from the YAML file.
The API path, backend address, backend API path, requires auth, allowed roles, max tokens, and refill rate fields are all populated here.

The `Config` struct contains one thing, a slice of RouteConfig structs.

Func: `LoadConfig(path string) (Config, error)`
- Attempts to open and parse the yaml file. If the file cannot be opened or the file cannot be parsed then the function returns an error. On success, the function returns the appropriately built `Config` struct.

Func: `ValidateConfig(cfg Config) error`
- Parses the config object returned from the `LoadConfig` function above and attempts to find any possible issues or misconfigurations, ex: (typo's, missing values, etc). 
- Returns `nil` if no issues or found or an error if not.  
