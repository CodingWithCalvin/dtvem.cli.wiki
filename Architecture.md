This page explains how dtvem works internally.

## Directory Structure

```
~/.dtvem/                      # Root directory
├── bin/                       # dtvem binaries (add to PATH first)
│   ├── dtvem(.exe)            # Main CLI executable
│   └── dtvem-shim(.exe)       # Shim template binary
├── shims/                     # Shim executables (add to PATH second)
│   ├── python(.exe)
│   ├── python3(.exe)
│   ├── pip(.exe)
│   ├── node(.exe)
│   ├── npm(.exe)
│   └── ...
├── versions/                  # Installed runtime versions
│   ├── python/
│   │   ├── 3.11.0/
│   │   └── 3.12.0/
│   └── node/
│       ├── 18.16.0/
│       └── 22.0.0/
└── config/
    └── runtimes.json          # Global version configuration
```

## How Shims Work

dtvem uses a **shim-based architecture**. All runtime executables are intercepted by small Go binaries that determine the correct version to run.

```
User runs: python --version
    ↓
~/.dtvem/shims/python (shim intercepts)
    ↓
Reads .dtvem/runtimes.json → {"python": "3.11.0"}
    ↓
Executes: ~/.dtvem/versions/python/3.11.0/bin/python --version
```

### Why Shims?

1. **No shell integration required** - Works in any shell (cmd, PowerShell, bash, zsh, fish)
2. **Automatic version switching** - Just `cd` to a project directory
3. **Transparent** - Commands behave exactly as expected
4. **Cross-platform** - Same architecture on Windows, macOS, and Linux

### Shim Binary Size

The shim binary is optimized for size and startup speed:
- Uses `ShimProvider` interface (minimal dependencies)
- Go linker eliminates unused code (like `net/http`)
- Result: ~4.5MB binary with ~5-10ms overhead

## Version Resolution

When you run a shimmed command, dtvem resolves the version in this order:

1. **Local config**: `.dtvem/runtimes.json` in current or parent directories
2. **Global config**: `~/.dtvem/config/runtimes.json`
3. **System fallback**: Falls back to system PATH if not configured

The shim walks up the directory tree looking for `.dtvem/runtimes.json` until it finds the git root or filesystem root.

### Missing Version Handling

When a configured version isn't installed:

```bash
$ python --version
✗ Python 3.11.0 is configured but not installed
→ To install, run: dtvem install python 3.11.0
```

### System PATH Fallback

When no dtvem version is configured, shims fall back to system installations:

```bash
$ python --version
→ No dtvem version configured for Python
→ Using system installation: /usr/bin/python3
→ To manage with dtvem, run: dtvem install python <version>

Python 3.11.2
```

This makes dtvem non-disruptive - you can migrate runtimes one at a time.

## Automatic Reshim

When you install global packages (like `typescript`, `eslint`, `black`), dtvem detects it and offers to update shims:

```bash
$ npm install -g typescript
[... npm output ...]

→ Global packages were installed/removed
Run 'dtvem reshim' to update shims? [Y/n]: ← Press Enter
✓ Shims updated successfully

$ tsc --version  ← Works immediately!
Version 5.3.3
```

**Detected commands:**
- `npm install -g` / `npm uninstall -g`
- `pip install` / `pip uninstall`

## Plugin System

dtvem uses an embedded plugin system with a registry pattern. Each runtime provider owns its shim definitions.

### Provider Interfaces

Providers implement two interfaces:

```go
// ShimProvider - minimal interface used by the shim binary
// Excludes heavy dependencies to keep shim fast and small
type ShimProvider interface {
    Name() string                                    // e.g., "python"
    DisplayName() string                             // e.g., "Python"
    Shims() []string                                 // e.g., ["python", "python3", "pip"]
    ExecutablePath(version string) (string, error)
    IsInstalled(version string) (bool, error)
    ShouldReshimAfter(shimName, args) bool           // detect "npm install -g"
}

// Provider - full interface for CLI operations (embeds ShimProvider)
type Provider interface {
    ShimProvider
    Install(version string) error
    ListAvailable() ([]AvailableVersion, error)     // requires net/http
    DetectInstalled() ([]DetectedVersion, error)
    // ... more methods
}
```

**Why two interfaces?** The shim binary runs on every command. By using `ShimProvider`, Go's linker eliminates unused code (like `net/http`), keeping the shim small and fast.

### Adding a New Runtime

1. Create `src/runtimes/<name>/provider.go`
2. Implement the `Provider` interface
3. Import in `src/main.go` and `src/cmd/shim/main.go`

```go
// Runtimes auto-register on startup
func init() {
    runtime.Register(NewProvider())
}
```

The shim mappings are automatically registered via `Shims()`, and automatic reshim detection works via `ShouldReshimAfter()`.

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
│   │   ├── path/             # PATH configuration (platform-specific)
│   │   ├── runtime/          # Plugin system core
│   │   ├── shim/             # Shim management
│   │   └── ui/               # Colored output & progress
│   ├── runtimes/             # Runtime providers
│   │   ├── python/
│   │   └── node/
│   └── main.go
├── .github/workflows/        # CI/CD workflows
├── dist/                     # Build outputs
├── schemas/                  # JSON schemas
└── package.json              # npm scripts for development
```
