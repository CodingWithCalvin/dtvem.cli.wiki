Get up and running with dtvem in 5 minutes.

## 1. Install dtvem

**Windows (PowerShell):**
```powershell
irm https://github.com/dtvem/dtvem/releases/latest/download/install.ps1 | iex
```

**macOS / Linux:**
```bash
curl -fsSL https://github.com/dtvem/dtvem/releases/latest/download/install.sh | bash
```

## 2. Install a Runtime

```bash
# Install Python
dtvem install python 3.11.0

# Install Node.js
dtvem install node 20.0.0
```

To see available versions:
```bash
dtvem list-all python
dtvem list-all node --filter 20
```

## 3. Set Global Defaults

```bash
dtvem global python 3.11.0
dtvem global node 20.0.0
```

Now `python` and `node` will use these versions everywhere.

## 4. Set Project-Specific Versions

In your project directory:

```bash
dtvem local python 3.10.0
dtvem local node 18.16.0
```

This creates `.dtvem/runtimes.json`:
```json
{
  "python": "3.10.0",
  "node": "18.16.0"
}
```

When you run commands in this directory, dtvem uses these versions automatically.

## 5. Migrate Existing Installations

Already have nvm or pyenv? Migrate seamlessly:

```bash
dtvem migrate node
dtvem migrate python
```

dtvem will:
- Detect your existing installations
- Install versions via dtvem
- Preserve your global packages (npm, pip)
- Optionally clean up old installations

## Common Workflows

### Check Current Versions

```bash
dtvem current
```

Output:
```
python: 3.11.0 (global)
node: 18.16.0 (local: .dtvem/runtimes.json)
```

### List Installed Versions

```bash
dtvem list python
dtvem list node
```

### Uninstall a Version

```bash
dtvem uninstall python 3.9.0
```

### Freeze Global Config to Local

Copy your global versions to a project config:

```bash
dtvem freeze
```

### Install All Versions from Config

When joining a project with `.dtvem/runtimes.json`:

```bash
dtvem install
```

Or skip confirmation:
```bash
dtvem install --yes
```

## Auto-Install Missing Versions

When you run a command that needs a version not yet installed:

```
$ python --version
! Python 3.11.0 is not installed
> Install it now? [Y/n]: y
> Installing Python 3.11.0...
v Successfully installed Python 3.11.0
Python 3.11.0
```

Control with `DTVEM_AUTO_INSTALL`:
- `false` - Disable prompts (for CI)
- `true` - Auto-install without prompting
- Not set - Interactive prompt (default)

## System Fallback

If no dtvem version is configured, commands fall back to system installations:

```
$ python --version
> No dtvem version configured for Python
> Using system installation: /usr/bin/python3
Python 3.11.2
```

This makes migration gradual and non-disruptive.

## Next Steps

- [Commands](Commands) - Full command reference
- [Configuration](Configuration) - Configuration options
- [Competitive Analysis](Competitive-Analysis) - vs nvm, pyenv, asdf, mise
