## Installation Commands

### `init`

Initialize dtvem directories and configure PATH.

```bash
dtvem init
```

Run once after installation. Sets up `~/.dtvem` structure and adds directories to PATH.

### `install`

Install a runtime version or all versions from config.

```bash
# Install specific version
dtvem install python 3.11.0
dtvem install node 20.0.0

# Install all versions from .dtvem/runtimes.json
dtvem install
dtvem install --yes  # Skip confirmation
```

### `uninstall`

Remove an installed version.

```bash
dtvem uninstall python 3.10.0
dtvem uninstall node 18.16.0
```

## Version Management

### `global`

Set the global default version.

```bash
dtvem global python 3.11.0
dtvem global node 20.0.0
```

Stored in `~/.dtvem/config/runtimes.json`.

### `local`

Set the version for the current directory.

```bash
dtvem local python 3.10.0
dtvem local node 18.16.0
```

Creates or updates `.dtvem/runtimes.json` in current directory.

### `current`

Show currently active versions.

```bash
# Show all
dtvem current

# Show specific runtime
dtvem current python
```

Output shows source (global/local) for each version.

### `freeze`

Create local config from global versions.

```bash
dtvem freeze
```

Copies `~/.dtvem/config/runtimes.json` to `.dtvem/runtimes.json`.

## Listing Commands

### `list`

List installed versions.

```bash
# List all installed versions (all runtimes)
dtvem list

# List installed versions for specific runtime
dtvem list python
dtvem list node
```

When run without arguments, shows all installed versions grouped by runtime with `(global)` indicator next to the global default version.

### `list-all`

List all available versions for download.

```bash
dtvem list-all python
dtvem list-all node

# Filter results
dtvem list-all python --filter 3.11
dtvem list-all node --filter 20
```

## Migration & Maintenance

### `migrate`

Import existing installations from other version managers.

```bash
dtvem migrate node    # From nvm, fnm, system
dtvem migrate python  # From pyenv, system
```

Features:
- Detects existing installations
- Preserves global packages
- Offers cleanup of old installations

### `reshim`

Regenerate shim binaries.

```bash
dtvem reshim
```

Usually automatic. Run manually after installing global packages if needed.

### `which`

Show path to a command.

```bash
dtvem which python
dtvem which node
dtvem which npm
```

### `where`

Show installation directory.

```bash
dtvem where python 3.11.0
dtvem where node 20.0.0
```

## Information

### `version`

Show dtvem version.

```bash
dtvem version
```

### `help`

Show help.

```bash
dtvem help
dtvem help install
dtvem help migrate
```

## Command Summary

| Command | Description |
|---------|-------------|
| `init` | Initialize dtvem |
| `install [runtime] [version]` | Install version(s) |
| `uninstall <runtime> <version>` | Remove a version |
| `list [runtime]` | List installed versions |
| `list-all <runtime>` | List available versions |
| `global <runtime> <version>` | Set global default |
| `local <runtime> <version>` | Set local version |
| `current [runtime]` | Show active versions |
| `freeze` | Copy global to local config |
| `migrate <runtime>` | Import existing installations |
| `reshim` | Regenerate shims |
| `which <command>` | Show command path |
| `where <runtime> [version]` | Show install directory |
| `version` | Show dtvem version |
| `help [command]` | Show help |
