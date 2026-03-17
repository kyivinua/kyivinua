# AGENTS.md

## Cursor Cloud specific instructions

### Repository state

This is a Go-oriented repository (`kyivinua`). As of initial setup, the repo contains only a `README.md` with no source code, dependencies, or services.

### Go tooling

- **Go 1.22.2** is installed at `/usr/lib/go-1.22`.
- **golangci-lint 1.62.2** is installed at `$(go env GOPATH)/bin/golangci-lint`.
- `GOPATH/bin` is on the `PATH` via `~/.bashrc`. If commands like `golangci-lint` are not found, run `export PATH="$PATH:$(go env GOPATH)/bin"`.

### Development commands

Once source code is added:

- **Lint**: `golangci-lint run ./...`
- **Test**: `go test ./...`
- **Build**: `go build ./...`
- **Run**: `go run .` (or the appropriate main package path)

### Conventions (from user preferences)

- Use standard library over external dependencies when possible.
- Table-driven tests (`tests := []struct{...}`).
- Strict error handling: wrap errors with `fmt.Errorf("%w", err)`, never ignore or `panic`.
- Exported identifiers must have Godoc comments starting with the exact name.
