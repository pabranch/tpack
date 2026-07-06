# tpack Agent Guide

## Core Commands
- **Build**: `make build` (outputs to `dist/tpack`).
- **Lint**: `make lint` / `make lint-fix` (requires `golangci-lint`).
- **Test**:
  - `make test` or `make test-unit`: Core logic in `internal/`.
  - `make test-integration`: Integration tests in `tests/integration/`.
  - `make test-e2e`: End-to-end tests in `tests/e2e/`.
  - `make test-all`: Runs all of the above.
- **Docs**: `make docs-serve` (requires `pip install -r requirements.txt`).

## Architecture & Entrypoints
- **Go Binary**: `cmd/tpack/main.go` is the primary entrypoint.
- **TPM Shim**: `tpm` script in the root is a shell shim for TPM compatibility. It delegates to the `tpack` binary via `lib/find_binary.sh`.
- **TMUX Bindings**: Scripts in `bindings/` (e.g., `install_plugins`) are invoked by tmux keybindings.
- **Logic Packages**: Modularized under `internal/`.
  - `internal/config`: Handles tmux options (`@tpack-*`, `@tpm-*`) and env vars (`TPACK_PLUGIN_PATH`, `TMUX_PLUGIN_MANAGER_PATH`).
  - `internal/registry`: Manages plugin registry fetching from GitHub.
  - `internal/tui` & `internal/ui`: Terminal interface logic.

## Key Facts & Constraints
- **Compatibility**: Strictly maintains backward compatibility with TPM configs and options.
- **Paths**: Default plugin path is `~/.tmux/plugins/`.
- **Binary Search**: Shell scripts locate the `tpack` binary using `lib/find_binary.sh`. Ensure this logic is preserved if moving the binary.
- **Tooling**: Uses `mise` for tool management (`go`, `golangci-lint`, `goreleaser`, `make`).
- **Minimum Tmux**: 1.9 (internally represented as `109`).

## Development Workflow
- **Bootstrap**: Run `mise install` once before `make` to install pinned tools. This is critical because `make lint` may attempt to install an incompatible `golangci-lint` version if the pinned one isn't already on your `$PATH`.
- **Verification**: Always run `make lint` and `make test` before completing tasks.
- **Local Testing**: For smoke testing in tmux, copy the built binary: `cp dist/tpack ./tpack` (ignored by git).
- **CLI Changes**: If modifying CLI behavior, verify the `tpm` shim and `bindings/` scripts still function.
- **New Features**: Consider if a legacy `@tpm-*` equivalent option should also be supported for backward compatibility.

## Testing Quirks
- **Race Detector**: Enabled by default in all `Makefile` test targets. Note that this requires `CGO_ENABLED=1` and a working C compiler (e.g., `gcc`). If `gcc` is missing, run tests directly with `go test` and without the `-race` flag.
- **Known Failures**: `internal/git/cli` has tests (e.g., `TestCloner_CloneWithCommitSHA`) that fail under Git 2.43+ due to `--end-of-options` injection. This is a known issue and does not affect the built binary's runtime behavior.
- **Tmux Dependency**: Integration and E2E tests require a working `tmux` environment.
