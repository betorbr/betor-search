<!-- bmad:context -->
<!-- Verified 2026-10-30 against 9b351531e9b7d8a56cdb59fb3fada1e5bc5e814c. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## Betor Search

Betor Search is a Go 1.26 HTTP service that exposes a BeTor-backed search API and health endpoint. It integrates BeTor catalog data for clients such as Prowlarr. Planning artifacts live under `_bmad-output/`, with API and Prowlarr references under `docs/`.

## Policy

- Keep the HTTP bootstrap in `cmd/server`, business logic in `internal/*/application`, and handlers in `internal/*/transport`.
- Read runtime configuration from environment variables; never commit secrets or credentials.
- Preserve the `/health` contract and the public search route semantics unless code and tests are updated together.

## Where things are

- Runtime entry point: `cmd/server/main.go`
- Search service and catalog sync: `internal/search/application/service.go`
- Health service and response contract: `internal/health/application/service.go`, `internal/health/contract/response.go`
- BeTor API OpenAPI specification: `docs/betor/openapi.json`
- When editing `betor-search.yml`, follow `docs/prowlarr/cardigann-yml-definition.md`; the local definition is `betor-search.yml`
- Planning and operational docs: `_bmad-output/`, `docs/`, `README.md`

## Running and verifying

- Use `go test ./...` for the project suite.
- Use `go build -trimpath -ldflags "-s -w" -o betor-search ./cmd/server` for the release-style binary.
- Run locally with `go run ./cmd/server`; do not assume `go run .` or another wrapper.

## Conventions that differ from defaults

- Keep the HTTP port configurable through `PORT`, defaulting to `8080`.
- Use env-driven overrides for sync behavior: `BETOR_SEARCH_DOWNLOAD_ITEMS_URL` and `BETOR_SEARCH_UPDATE_INTERVAL_MINUTES`.
- Keep service catalog sync in memory and refresh on the configured interval; do not persist catalog state into the repo.
- Use the public catalog URL `https://v1.betor.top/download-items/`; the gateway routes it to the same BeTor operation documented as `/v1/admin/download-items/`. Do not substitute an admin-only URL.

## Known pitfalls

- The server reads environment variables at startup and uses them to set the catalog sync interval and default catalog source; changing them during runtime is not the intended path.
- The catalog sync process is public and should not require a Basic auth header.
- The default health endpoint is `/health`; changing the route or the response shape without updating tests and callers is a compatibility break.

<!-- /bmad:context -->
