## Configuration Files

### Local Configuration

**File:** `.dtvem/runtimes.json` (in project directory)

```json
{
  "python": "3.11.0",
  "node": "18.16.0"
}
```

- Created with `dtvem local` or `dtvem freeze`
- Takes precedence over global configuration
- Commit to version control for team consistency

### Global Configuration

**File:** `~/.dtvem/config/runtimes.json`

```json
{
  "python": "3.12.0",
  "node": "20.0.0"
}
```

- Created with `dtvem global`
- Used when no local config exists
- Personal defaults across all projects

### JSON Schema

IDE autocomplete and validation available:

```json
{
  "$schema": "https://raw.githubusercontent.com/dtvem/dtvem/main/schemas/runtimes.schema.json",
  "python": "3.11.0",
  "node": "18.16.0"
}
```

## Version Resolution

dtvem resolves versions in this order:

1. **Local**: `.dtvem/runtimes.json` in current or parent directories
2. **Global**: `~/.dtvem/config/runtimes.json`
3. **System**: Falls back to system PATH if not configured

The shim walks up the directory tree looking for `.dtvem/runtimes.json` until it finds the git root or filesystem root.

## Environment Variables

### `DTVEM_ROOT`

Override the default dtvem directory.

**Default:** `~/.dtvem`

```bash
export DTVEM_ROOT=/custom/path
```

### `DTVEM_AUTO_INSTALL`

Control auto-install behavior when a configured version is missing.

| Value | Behavior |
|-------|----------|
| `false` | Disable prompts (useful for CI) |
| `true` | Auto-install without prompting |
| Not set | Interactive prompt (default) |

**Examples:**

```bash
# CI environment - fail if version missing
export DTVEM_AUTO_INSTALL=false

# Development - auto-install missing versions
export DTVEM_AUTO_INSTALL=true
```

## Directory Structure

```
~/.dtvem/
├── bin/                         # dtvem executables
│   ├── dtvem(.exe)              # Main CLI
│   └── dtvem-shim(.exe)         # Shim template
├── shims/                       # Runtime shims
│   ├── python(.exe)
│   ├── python3(.exe)
│   ├── pip(.exe)
│   ├── node(.exe)
│   └── npm(.exe)
├── versions/                    # Installed runtimes
│   ├── python/
│   │   ├── 3.11.0/
│   │   └── 3.12.0/
│   └── node/
│       ├── 18.16.0/
│       └── 20.0.0/
└── config/
    └── runtimes.json            # Global config
```

## Supported Runtimes

| Runtime | Shims |
|---------|-------|
| Python | `python`, `python3`, `pip`, `pip3` |
| Node.js | `node`, `npm`, `npx` |

Additional shims are created for global packages (e.g., `typescript`, `eslint`, `black`, `pytest`).

## Auto-Reshim

When you install global packages, dtvem detects it and offers to update shims:

```
$ npm install -g typescript
[... output ...]

> Global packages were installed/removed
Run 'dtvem reshim' to update shims? [Y/n]:
```

Detected commands:
- `npm install -g` / `npm uninstall -g`
- `pip install` / `pip uninstall`

## Tips

### Team Projects

1. Create `.dtvem/runtimes.json` in your project root
2. Commit to version control
3. Team members run `dtvem install` after cloning

### CI/CD

```yaml
# GitHub Actions example
- name: Install runtimes
  run: |
    export DTVEM_AUTO_INSTALL=false
    dtvem install --yes
```

### Multiple Projects

Each project can have different versions:

```
~/project-a/.dtvem/runtimes.json  # Python 3.11, Node 18
~/project-b/.dtvem/runtimes.json  # Python 3.10, Node 20
```

Just `cd` to the project and the correct versions are used automatically.
