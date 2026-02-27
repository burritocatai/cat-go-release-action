# cat-go-release-action

Reusable GitHub Actions workflow for releasing Go projects. Handles semantic versioning, cross-platform binary builds, Docker image publishing, and GitHub Releases.

## What it does

1. **Auto-tags** based on conventional commit messages (`feat:` → minor, `BREAKING:`/`feat!:`/`fix!:` → major, everything else → patch)
2. **Builds binaries** for linux/amd64, linux/arm64, darwin/amd64, darwin/arm64, windows/amd64
3. **Builds and pushes Docker images** (optional) to GHCR with multi-platform support
4. **Creates a GitHub Release** with changelog and attached binaries

## Usage

Create a workflow in your repo (e.g., `.github/workflows/release.yml`):

```yaml
name: Release
on:
  push:
    branches: [main]
    paths-ignore: [".github/**"]

permissions:
  contents: write
  packages: write

jobs:
  release:
    uses: burritocatai/cat-go-release-action/.github/workflows/release.yml@main
    with:
      binary-name: myapp
    secrets: inherit
```

### Without Docker

```yaml
jobs:
  release:
    uses: burritocatai/cat-go-release-action/.github/workflows/release.yml@main
    with:
      binary-name: myapp
      docker-enabled: false
    secrets: inherit
```

### With custom ldflags

```yaml
jobs:
  release:
    uses: burritocatai/cat-go-release-action/.github/workflows/release.yml@main
    with:
      binary-name: myapp
      version-package: github.com/myorg/myapp/internal/build
      version-variable: Version
      extra-ldflags: "-X github.com/myorg/myapp/internal/build.Commit=${{ github.sha }}"
    secrets: inherit
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `binary-name` | Yes | — | Name of the binary to build |
| `go-version-file` | No | `go.mod` | Path to file containing Go version |
| `build-target` | No | `.` | Go build target path |
| `version-package` | No | `main` | Go package path for version ldflags |
| `version-variable` | No | `version` | Go variable name for version ldflags |
| `extra-ldflags` | No | `""` | Additional ldflags for go build |
| `docker-enabled` | No | `true` | Whether to build and push a Docker image |
| `docker-platforms` | No | `linux/amd64,linux/arm64` | Docker build platforms |
| `docker-registry` | No | `ghcr.io` | Docker registry |

## Outputs

| Output | Description |
|--------|-------------|
| `version` | The version tag that was created (e.g., `v1.2.3`) |
| `tag-created` | Whether a new tag was created (`true`/`false`) |

## Requirements

- The calling workflow must set `permissions: contents: write` (and `packages: write` if using Docker)
- The calling workflow must pass `secrets: inherit`
- The repo must have a `go.mod` file (or specify `go-version-file`)
- If Docker is enabled, the repo must have a `Dockerfile`
