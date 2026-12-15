# project-template

project description

## Prerequisites

Install Nix. The development shell defined in `shell.nix` provides the project toolchain (Go, `golangci-lint`, `gopls`, `gnumake`, `gcc`, `goreleaser`, `yq-go`, `jq`, `git`) and the `init-template` helper. Run every project command inside this shell so local tools match the versions the repository expects.

## Quick start

Enter the development shell and run the initializer. It prompts for the project name, GitHub owner, build operating systems, maintainer, description, and license, and offers defaults from the checkout and git config.

```sh
nix-shell
init-template
```

The initializer rewrites:

- the README heading
- release metadata in `.goreleaser.yaml` (homepage, maintainer, description, license, build OSes, and `project_name` when the name differs from the directory)
- the module path in `go.mod`
- Go imports matching `github.com/my/project` in `.go` files
- `local-prefixes` in `.golangci.yml`

Review the result with `git diff` before committing. The script also prints a note when the Makefile `PACKAGE` value may need adjusting because the project name differs from the directory name.

## Development

Run all commands through `nix-shell`:

```sh
nix-shell --run "make check"
```

`make check` runs `fmt-check`, `test`, `lint`, and `build`.

Bare `make` runs the default target, `run`, which builds the program and starts it in the foreground. Always name an explicit target.

| Target | Action |
|---|---|
| `make run` | Run `cmd/main.go` |
| `make build` | Clean, then build the binary into `build/package/` with version ldflags |
| `make clean` | Remove the built binary |
| `make test` | Run unit tests (`go test ./...`) |
| `make tests` | Alias for `test` |
| `make race` | Run tests with the race detector |
| `make fmt` | Format Go sources with `gofmt -s -w .` |
| `make fmt-check` | Fail when Go files need formatting |
| `make lint` | Run `golangci-lint run` |
| `make check` | Run `fmt-check`, `test`, `lint`, and `build` |
| `make bench` | Run benchmarks with memory statistics |
| `make gen-proto` | Regenerate Go code from protobuf definitions |
| `make install-proto` | Install `protoc-gen-go` |

## Repository layout

- `cmd/`: program entrypoint (`cmd/main.go`)
- `internal/`: internal packages, including `internal/version.go` for build variables
- `docs/guides/`: development workflow guide
- `docs/guidelines/`: shared guidelines index, `go/` pack with the `optimization/` reference, and `rust/` pack
- `.github/workflows/`: GitHub Actions workflows, including Dependabot checks and release automation
- `shell.nix`: development shell and `init-template` helper
- `Makefile`: build, test, lint, and proto targets
- `.goreleaser.yaml`: release build and packaging configuration
- `.golangci.yml`: linter configuration

## Documentation

- [AGENTS.md](AGENTS.md): repository layout and agent instructions
- [docs/guides/workflow.md](docs/guides/workflow.md): development workflow
- [docs/guidelines/README.md](docs/guidelines/README.md): coding guidelines index
- [docs/guidelines/go/README.md](docs/guidelines/go/README.md): Go guidelines
- [docs/guidelines/rust/README.md](docs/guidelines/rust/README.md): Rust guidelines

## Workflows and release

Dependabot pull requests are checked by `.github/workflows/dependabot-check.yml`, which runs `go test ./...` for PRs authored by `dependabot[bot]`. When that check succeeds, `.github/workflows/automerge-dependabot.yml` merges the matching Dependabot PR. Ordinary pull requests do not run CI in this template; add a workflow for your own PR checks.

Push a semantic version tag such as `v1.2.3` to trigger `.github/workflows/releaser.yaml`. The workflow runs goreleaser to build binaries, archives, checksums, and deb, rpm, and archlinux packages, then publishes a GitHub release. A manual `workflow_dispatch` run produces a snapshot build instead.
