Sentinel currently uses a simple CI pipeline to automatically build, test, and containerize the Go API gateway. Deployment stage coming soon.

Pipeline lives at `.github/workflows/ci.yml`

Current State
---------------
One job (`build`) on `ubuntu-latest`, running on push and pull request against `main` and `develop`:
1. Checkout
2. Install Go
3. `go build ./...`
4. `go test ./...`
5. `docker build -t sentinel-gateway .`

Set `concurrency` option to cancel current commit when a newer commit lands on the same branch.