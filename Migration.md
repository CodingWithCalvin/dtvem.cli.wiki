dtvem can detect and migrate existing runtime installations from other version managers.

## Quick Migration

```bash
# Migrate Node.js from nvm/fnm/system
dtvem migrate node

# Migrate Python from pyenv/system
dtvem migrate python
```

## How Migration Works

1. **Detection**: Scans for existing installations from various sources
2. **Selection**: Choose which versions to migrate
3. **Installation**: Installs versions via dtvem
4. **Package preservation**: Reinstalls global packages (npm, pip)
5. **Cleanup**: Optionally removes old installations

## Example: Migrating from nvm

```bash
$ dtvem migrate node

🔍 Scanning for Node.js installations...

Found 3 installation(s):
  [1] v22.0.0  (system) /usr/local/bin/node ✓
  [2] v18.16.0 (nvm)    ~/.nvm/versions/node/v18.16.0/bin/node
  [3] v20.11.0 (fnm)    ~/.fnm/node-versions/v20.11.0/bin/node

Select versions to migrate:
  Enter numbers separated by commas, or 'all': 1,2

Migrating Node.js v22.0.0...
  → Detecting global packages... (typescript, eslint, prettier)
  → Installing Node.js v22.0.0...
  → Reinstalling 3 global package(s)...
  ✓ Installed successfully

Migration complete! 2/2 version(s) installed.
```

## Cleanup Old Installations

After migration, dtvem offers to clean up old installations:

```
Cleanup Old Installations
→ You have successfully migrated to dtvem. Would you like to clean up?
→ This helps prevent PATH conflicts and version confusion.

Old installation: v22.0.0 (system)
  Location: /usr/local/bin/node
⚠ Manual removal required
→ To uninstall:
  If installed via Homebrew: brew uninstall node
  Manual removal: sudo rm -rf /usr/local/bin/node

Old installation: v18.16.0 (nvm)
  Location: ~/.nvm/versions/node/v18.16.0
Remove this installation? [y/N]: y
→ Removing Node.js v18.16.0 from nvm...
✓ Removed Node.js v18.16.0 from nvm

✓ Removed 1 old installation(s)
⚠ PATH Conflict Warning
→ You have 1 old installation(s) remaining
→ Consider removing them manually to avoid confusion
```

## Supported Migration Sources

### Node.js

| Source | Detection | Automated Cleanup |
|--------|-----------|-------------------|
| System (Windows) | Registry, Program Files | Manual |
| System (macOS) | Homebrew, /usr/local | Manual (instructions provided) |
| System (Linux) | /usr/bin, /usr/local | Manual |
| nvm | ~/.nvm/versions | Yes |
| fnm | ~/.fnm/node-versions | Yes |

### Python

| Source | Detection | Automated Cleanup |
|--------|-----------|-------------------|
| System (Windows) | Registry, AppData | Manual |
| System (macOS) | Homebrew, /usr/local | Manual (instructions provided) |
| System (Linux) | /usr/bin | Manual |
| pyenv | ~/.pyenv/versions | Yes |
| pyenv-win | %USERPROFILE%\.pyenv | Yes |

## Global Package Preservation

dtvem automatically detects and reinstalls global packages during migration:

**Node.js packages:**
- typescript, eslint, prettier
- webpack, vite, create-react-app
- Any globally installed npm package

**Python packages:**
- black, pylint, pytest
- pip-tools, pipx
- Any package with entry points

## Tips

### Gradual Migration

You don't need to migrate everything at once. dtvem falls back to system installations when no version is configured:

```bash
# Migrate Node.js first
dtvem migrate node
dtvem global node 20.0.0

# Continue using system Python until you're ready
python --version  # Uses system Python
```

### Verify Migration

After migration, verify everything works:

```bash
# Check active versions
dtvem current

# List installed versions
dtvem list

# Verify commands work
node --version
python --version
```

### PATH Conflicts

If you see warnings about PATH conflicts after migration, ensure:

1. `~/.dtvem/bin` and `~/.dtvem/shims` are at the **beginning** of your PATH
2. Old version manager directories (like `~/.nvm/`) are removed from PATH
3. Restart your terminal after making changes

### Clean Break

For a clean migration without keeping old installations:

```bash
# Migrate and immediately accept cleanup prompts
dtvem migrate node
# Select 'y' for each cleanup prompt

# Or migrate, then manually uninstall old version managers
nvm unload
rm -rf ~/.nvm

pyenv uninstall --all
rm -rf ~/.pyenv
```
