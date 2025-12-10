This page covers contributing to dtvem, development setup, and CI/CD workflows.

## Prerequisites

- Go 1.23 or higher
- Git
- Node.js (for git hooks) - managed via dtvem, see `.dtvem/runtimes.json`

## Setup

```bash
# Clone the repository
git clone https://github.com/dtvem/dtvem.git
cd dtvem

# Install Node.js via dtvem (if not already installed)
dtvem install

# Install dev dependencies (sets up git hooks for conventional commits)
npm install
```

## npm Scripts

Development tasks are available via npm:

| Script | Description |
|--------|-------------|
| `npm run format` | Format all Go source files |
| `npm run lint` | Run golangci-lint |
| `npm run test` | Run all tests |
| `npm run test:coverage` | Run tests with coverage report |
| `npm run build` | Build both CLI and shim binaries |
| `npm run install` | Build and install to ~/.dtvem/bin |
| `npm run clean` | Clean build artifacts |
| `npm run check` | Run format, lint, and test |

## Commit Convention

All commits must follow [Conventional Commits](https://www.conventionalcommits.org/).

PR titles become commit messages on squash merge, so ensure your PR title follows the format:

```
<type>(<scope>): <subject>
```

See [COMMIT_CONVENTION.md](https://github.com/dtvem/dtvem/blob/main/docs/COMMIT_CONVENTION.md) for full details.

## CI/CD Workflows

### Build & Test

Every push and PR triggers:
- Tests on Windows, macOS, and Linux
- Coverage reports posted as PR comments
- HTML coverage reports as downloadable artifacts

### Release Notes Generation

Release notes are automatically generated from merged PRs since the last release.

**Categories by Commit Type:**

| Category | Prefixes |
|----------|----------|
| Bug Fixes | `fix` |
| Performance & Improvements | `perf`, `refactor` |
| New Features | `feat` |
| Maintenance | `docs`, `style`, `test`, `build`, `ci`, `chore` |
| Other | Uncategorized |

**Entry Format:** `- PR title (#issue)` sorted by issue number.

### PR Commands

Add these as **comments** on your PR:

| Command | Effect |
|---------|--------|
| `/release-note <message>` | Feature this PR in the Highlights section |
| `/skip-changelog` | Exclude this PR from release notes |

Example:
```
/release-note Shim binary is now 56% smaller with faster startup
```

### Preview Changelog

Preview release notes before creating a release:
1. Go to [Actions → Preview Changelog](https://github.com/dtvem/dtvem/actions/workflows/preview-changelog.yml)
2. Click "Run workflow"
3. Review the generated changelog in the workflow output

### Release Process

1. Ensure all tests pass: `npm run check`
2. Push changes to `main` branch
3. Preview changelog (optional)
4. Trigger release workflow with version number

See [Releasing](https://github.com/dtvem/dtvem#releasing) in the README for full details.

## Shared Workflows

The changelog generation workflow is shared across the dtvem organization via [dtvem/.github](https://github.com/dtvem/.github). This allows:
- Consistent release notes across all org repos
- Centralized maintenance of changelog logic
- Easy updates to all repos at once

## Adding a New Runtime Provider

1. Create `src/runtimes/<name>/provider.go`
2. Implement the `Provider` interface (which includes all `ShimProvider` methods)
3. Import in `src/main.go` and `src/cmd/shim/main.go`

```go
// Runtimes auto-register on startup
func init() {
    runtime.Register(NewProvider())
}
```

See [Provider Interfaces](https://github.com/dtvem/dtvem#provider-interfaces) in the README for interface details.

## Project Structure

```
dtvem/
├── src/
│   ├── cmd/                  # CLI commands
│   │   ├── shim/             # Shim executable
│   │   ├── init.go           # Init command
│   │   ├── install.go
│   │   ├── migrate.go
│   │   └── ...
│   ├── internal/
│   │   ├── config/           # Configuration & paths
│   │   ├── download/         # Download utilities
│   │   ├── path/             # PATH configuration
│   │   ├── runtime/          # Plugin system core
│   │   ├── shim/             # Shim management
│   │   └── ui/               # Colored output
│   ├── runtimes/             # Runtime providers
│   │   ├── python/
│   │   └── node/
│   └── main.go
├── .github/workflows/        # CI/CD workflows
├── docs/                     # Documentation
├── dist/                     # Build outputs
└── package.json              # npm scripts
```

## Getting Help

- [GitHub Issues](https://github.com/dtvem/dtvem/issues) - Bug reports and feature requests
- [Discussions](https://github.com/dtvem/dtvem/discussions) - Questions and ideas
