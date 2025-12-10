This page covers contributing to dtvem, development setup, testing, and CI/CD workflows.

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

## Building

```bash
# Using npm (recommended)
npm run build

# Or directly with Go
go build -o dist/dtvem.exe ./src
go build -o dist/dtvem-shim.exe ./src/cmd/shim

# Build for specific platforms
GOOS=linux GOARCH=amd64 go build -o dist/dtvem ./src
GOOS=darwin GOARCH=arm64 go build -o dist/dtvem ./src
GOOS=windows GOARCH=amd64 go build -o dist/dtvem.exe ./src
```

## Testing

```bash
# Using npm (recommended)
npm run test
npm run test:coverage

# Or directly with Go
cd src && go test ./...
cd src && go test ./internal/config -v
cd src && go test -cover ./...
```

**Test Coverage (63+ tests):**
- `internal/config` - Path helpers, environment variables, version resolution
- `internal/path` - PATH checking, shim directory resolution
- `internal/shim` - Runtime shim name mapping, file operations
- `internal/runtime` - Version types, registry, provider contract test harness
- `internal/ui` - Output formatting functions
- `cmd` - Command validation and behavior
- `runtimes/node` - Node.js provider contract validation
- `runtimes/python` - Python provider contract validation

---

## Commit Convention

This project follows [Conventional Commits](https://www.conventionalcommits.org/).

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

| Type | Description |
|------|-------------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only changes |
| `style` | Code style changes (formatting) |
| `refactor` | Code refactoring |
| `perf` | Performance improvements |
| `test` | Adding or updating tests |
| `build` | Build system changes |
| `ci` | CI/CD configuration changes |
| `chore` | Other changes (maintenance) |
| `revert` | Revert a previous commit |

### Scopes

- `node` - Node.js provider
- `python` - Python provider
- `cli` - CLI commands
- `install` - Installation logic
- `migrate` - Migration functionality
- `shim` - Shim system
- `config` - Configuration handling
- `path` - PATH management
- `ui` - User interface / output

### Examples

```
feat(node): add support for Node.js 22.x
fix(python): correct version detection on Windows
docs: update installation instructions
chore(ci): add coverage reporting workflow
```

### Pull Requests

This project uses **squash merges**. The PR title becomes the commit message, so ensure it follows the format:

```
<type>(<scope>): <subject>
```

PR titles are validated automatically.

---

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

### Shared Workflows

The changelog generation workflow is shared across the dtvem organization via [dtvem/.github](https://github.com/dtvem/.github).

---

## Releasing

To create a new release:

1. **Ensure all tests pass:**
   ```bash
   npm run check
   ```

2. **Push changes to `main` branch**

3. **Preview changelog (optional):**
   - Go to Actions → Preview Changelog
   - Click "Run workflow"

4. **Trigger release workflow:**
   - Go to [Actions → Release](https://github.com/dtvem/dtvem/actions/workflows/release.yml)
   - Click "Run workflow"
   - Enter version number (e.g., `1.0.0`)
   - Click "Run workflow"

The workflow will:
- Validate version format (must be `X.Y.Z`)
- Run tests on all platforms
- Build binaries with version embedded
- Create git tag and GitHub Release
- Generate changelog from merged PRs

**Supported platforms:**
- Windows (amd64, arm64)
- macOS (amd64, arm64)
- Linux (amd64)

---

## Adding a New Runtime Provider

1. Create `src/runtimes/<name>/provider.go`
2. Implement the `Provider` interface
3. Import in `src/main.go` and `src/cmd/shim/main.go`

```go
package ruby

import "dtvem/internal/runtime"

type Provider struct{}

func NewProvider() *Provider {
    return &Provider{}
}

func init() {
    runtime.Register(NewProvider())
}

// Implement all Provider interface methods...
func (p *Provider) Name() string { return "ruby" }
func (p *Provider) DisplayName() string { return "Ruby" }
func (p *Provider) Shims() []string { return []string{"ruby", "gem", "bundle", "irb"} }
// ... etc
```

See [Architecture](Architecture) for interface details.

---

## Project Structure

```
dtvem/
├── src/
│   ├── cmd/                  # CLI commands
│   │   ├── shim/             # Shim executable
│   │   ├── init.go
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
├── dist/                     # Build outputs
├── schemas/                  # JSON schemas
└── package.json              # npm scripts
```

---

## Getting Help

- [GitHub Issues](https://github.com/dtvem/dtvem/issues) - Bug reports and feature requests
- [Discussions](https://github.com/dtvem/dtvem/discussions) - Questions and ideas
