# project-template

project description

## Quick start

Enter the development shell and run the template initializer. It prompts for the project name, owner, build targets, maintainer, description, and license, then applies them to the repository.

```sh
nix-shell
init-template
```

## Development

Run all checks inside the development shell:

```sh
nix-shell --run "make check"
```

Make targets:

- `make run`: run cmd/main.go
- `make build`: clean and build the binary into build/package/
- `make clean`: remove the built binary
- `make test`: run unit tests
- `make tests`: alias for test
- `make race`: run tests with the race detector
- `make fmt`: format Go sources with gofmt -s -w
- `make fmt-check`: fail when Go files need formatting
- `make lint`: run golangci-lint
- `make check`: run fmt-check, test, lint, and build
- `make bench`: run benchmarks with memory stats
- `make gen-proto`: regenerate Go code from protobuf definitions
- `make install-proto`: install protoc-gen-go

## Documentation

- [AGENTS.md](AGENTS.md): repository layout and agent instructions
- [docs/guides/workflow.md](docs/guides/workflow.md): development workflow
- [docs/guidelines/README.md](docs/guidelines/README.md): coding guidelines index
- [docs/guidelines/go/README.md](docs/guidelines/go/README.md): Go guidelines
- [docs/guidelines/rust/README.md](docs/guidelines/rust/README.md): Rust guidelines

## Release

Tag a release with a semantic version tag such as `v1.2.3` and push it. The GitHub workflow runs goreleaser to build binaries and packages for the configured platforms.
