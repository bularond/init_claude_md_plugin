# CLAUDE.md — Go Backend

## Project context
_HTTP backend service in Go. Describe what it serves._

## Stack
- Go 1.23+
- Modules (`go.mod`) — no GOPATH
- HTTP: standard library `net/http` with `chi` router (or `gin` if you need a fuller middleware ecosystem)
- DB: `pgx` (native Postgres driver) + `sqlc` (typed SQL → Go code generation)
- Migrations: `golang-migrate`
- Config: `envconfig` or `viper`
- Logging: `log/slog` (stdlib structured logging)
- Tests: standard `testing` + `testify/require` for assertions
- Linting: `golangci-lint`
- Hot reload in dev: `air`

## Setup
```bash
go mod download
migrate -path migrations -database "$DATABASE_URL" up
```

## Common tasks
```bash
air                          # dev with hot reload (.air.toml)
go run ./cmd/server
go test ./...                # all tests
go test -race -cover ./...   # race detector + coverage
golangci-lint run            # lint
go vet ./...
sqlc generate                # regenerate DB code from queries
migrate create -ext sql -dir migrations -seq <name>
```

## Conventions
- **Package layout** — `cmd/<binary>/main.go` for entrypoints, `internal/` for app code (not importable from outside), `pkg/` only for libraries you'd actually publish.
- **Errors are values.** Wrap with `fmt.Errorf("doing X: %w", err)`. Don't swallow them, don't `panic` in libraries.
- **Context everywhere.** Every function that does I/O takes `ctx context.Context` as the first arg. Pass it through.
- **Interfaces defined by the consumer**, not the producer. Keep them small (`io.Reader`-style).
- **No global state.** Inject DB, config, logger. `main.go` does the wiring.
- **Structs over `interface{}`.** Use generics for actually generic code, not as `any`.
- **HTTP handlers** — `http.HandlerFunc`-shaped. Decode → validate → call service → write response. Keep the handler thin.
- **Goroutines** — every `go func()` needs a clear lifetime. Use `errgroup.Group` for parallel work with shared cancellation.
- **Formatting** — `gofmt` is non-negotiable. CI enforces it.

## Where things live
- `cmd/server/main.go` — entry; reads config, builds dependencies, starts HTTP server.
- `internal/api/` — HTTP handlers, routes, middleware.
- `internal/service/` — business logic.
- `internal/store/` — DB layer (sqlc-generated + thin wrappers).
- `internal/store/queries/*.sql` — SQL files consumed by sqlc.
- `migrations/` — schema migrations.
- `Makefile` — common commands.

## Gotchas
- `nil` interfaces and `nil` concrete pointers differ: an interface holding a nil pointer is **not** equal to a nil interface. Watch return types.
- `for _, v := range slice { go f(v) }` — pre-1.22, `v` was shared; in 1.22+ it's per-iteration. Confirm your Go version.
- `time.After` inside a select leaks until firing — use `time.NewTimer` and `defer t.Stop()` for hot paths.
- The default HTTP server has no timeouts. Set `ReadHeaderTimeout`, `WriteTimeout`, `IdleTimeout` explicitly or you'll leak connections.
- `database/sql` connections are pooled — failing to fully consume `rows` (without `rows.Close()`) leaks pool slots.
