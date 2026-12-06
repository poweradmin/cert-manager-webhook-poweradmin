# AGENTS.md

This file guides coding agents and contributors working in this repository.

## Project

A Kubernetes cert-manager webhook that solves DNS-01 ACME challenges through the PowerAdmin API. It implements the cert-manager webhook `Solver` interface: `Present()` creates a TXT record and `CleanUp()` deletes it.

## Layout

- `main.go`: webhook entrypoint (requires the `GROUP_NAME` env var) and solver registration.
- `internal/solver/`: `solver.go` (Present/CleanUp, shared `resolveChallenge()` setup) and `config.go` (per-challenge config: serverURL, apiKeySecretRef, apiVersion, ttl, insecure).
- Zone resolution tries `ch.ResolvedZone` first, then walks up the FQDN labels; all zones are fetched once per challenge.
- `internal/poweradmin/`: PowerAdmin v2 API client (`client.go`, `X-API-Key` auth, implements the `DNSProvider` interface: GetZones, ListTXTRecords, CreateTXTRecord, DeleteRecord) and `Zone`/`Record` types (`types.go`). API v1 was removed in 0.3.0; `apiVersion: "v1"` fails with `ErrAPIv1Removed`.
- `deploy/cert-manager-webhook-poweradmin/`: Helm chart (Deployment, Service, RBAC, APIService, TLS PKI).
- `testdata/poweradmin-solver/`: fixtures for the conformance tests.
- `scripts/integration-test.sh`: manual check against a real PowerAdmin (`[SERVER_URL] [API_KEY] [ZONE_NAME]`).
- `main_test.go`: conformance suite (build tag `integration`, uses envtest).

## Commands

```bash
make build-local     # static webhook binary, CGO disabled
make build           # Docker image
make test-unit       # unit tests (./internal/...)
make lint            # golangci-lint
make check           # lint + unit tests, same as CI
make test            # conformance tests; needs envtest and TEST_ZONE_NAME
make setup-envtest   # download Kubernetes test binaries
make clean

go test -v -run TestFunctionName ./internal/poweradmin/
helm lint deploy/cert-manager-webhook-poweradmin
helm template test deploy/cert-manager-webhook-poweradmin --set service.port=8443   # Service and APIService ports must match
```

CI runs `go test -race ./...`, golangci-lint, `helm lint` and govulncheck. For the conformance run against a private zone set `TEST_DNS_SERVER` (for example `127.0.0.1:1055`); without it the fixture queries 8.8.8.8 and never sees the zone.

## Conventions

- Keep changes focused. Avoid unrelated refactors and dependency churn.
- Only the PowerAdmin v2 API is supported. `apiVersion: "v1"` fails with `ErrAPIv1Removed`. Keep the 4.2.x flat-list response fallback when touching client or config code.
- Format with `gofmt`. Prefer small functions and explicit error returns.
- Use table-driven tests for multiple cases. Reuse existing helpers, fakes and `testdata/` fixtures. Unit tests must not use the network; use `httptest` or mocks.
- The solver is idempotent: `Present()` skips an existing matching TXT record, and `CleanUp()` deletes exact matches only.
- Config comes per challenge from `ChallengeRequest.Config`, not global state. The API key is read from a Kubernetes Secret at solve time and is not cached.
- Defaults: API version "v2", TTL 120 seconds. Keep README examples, Helm values and code defaults aligned.
- Client hardening, do not regress: redirects are never followed (`CheckRedirect` returns `ErrUseLastResponse`, because a followed 3xx turns POST/DELETE into GET and silently drops the write), response reads are capped at 1 MiB with an explicit error, empty record IDs are rejected before DELETE, and v2 create responses must contain a `record` object.
- Update `README.md` when install steps, configuration fields or user-facing behavior change. Add a row to its compatibility table when support boundaries change (backend support, Go floor). Update chart docs and values for Helm-facing changes.
- Do not commit generated output from `_out/`, `bin/` or local builds.
- Code comments: 2-3 lines at most. State the constraint and its consequence.

## Lint notes

- golangci-lint is pinned in `.github/workflows/lint.yaml`. Use the same version locally; a newer one reports findings CI does not.
- `.golangci.yaml` sets `goconst.ignore-tests: true`. Removing it brings back table-test literal findings.
- govulncheck fails on new Go standard library advisories. Fix them by bumping the `go` directive in `go.mod` and the affected `x/*` modules.

## Releases and versioning

release-please owns versions, `CHANGELOG.md` and the chart `version`/`appVersion` in `Chart.yaml`. Do not edit these by hand.

## Commits

- Semantic format, title only: `type(scope): short description`. Types: feat, fix, refactor, chore, ci, docs, test, deps. Scope is optional.
- Group commits by logical change.
- A Co-Authored-By trailer for an AI assistant is welcome.
