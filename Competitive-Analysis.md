## Quick Comparison

| Tool | Windows | macOS | Linux | Shell Integration | Multi-Runtime |
|------|---------|-------|-------|-------------------|---------------|
| **dtvem** | First-class | Yes | Yes | **Not required** | Yes |
| nvm | No | Yes | Yes | Required | No (Node only) |
| pyenv | No | Yes | Yes | Required | No (Python only) |
| asdf | No | Yes | Yes | Required | Yes (500+ plugins) |
| mise | Limited | Yes | Yes | Required | Yes (100+ backends) |
| volta | Limited | Yes | Yes | Required | No (Node only) |
| fnm | Yes | Yes | Yes | Required | No (Node only) |

---

## nvm

[nvm](https://github.com/nvm-sh/nvm) (Node Version Manager) is the most popular Node.js version manager for Unix systems.

| Feature | dtvem | nvm | nvm-windows |
|---------|-------|-----|-------------|
| **Platform** | All | Unix only | Windows only |
| **Shell integration** | Not needed | Required | Not needed |
| **Multi-runtime** | Yes | No | No |
| **Same codebase** | Yes | - | No (separate project) |
| **Global package migration** | Yes | No | No |
| **Project-local versions** | `.dtvem/runtimes.json` | `.nvmrc` | `.nvmrc` |
| **Auto-install missing** | Yes | No | No |
| **System fallback** | Yes | No | No |

### The Windows Problem

nvm does not support Windows. A separate project, [nvm-windows](https://github.com/coreybutler/nvm-windows), exists but:

- Different codebase, different maintainers
- Different behavior and commands
- Different bugs and limitations
- Teams using both platforms deal with inconsistencies

**dtvem:** Single codebase works identically on Windows, macOS, and Linux.

### Shell Integration

**nvm requires** adding to your shell config:

```bash
# ~/.bashrc or ~/.zshrc
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

**dtvem requires nothing.** Install and use immediately in any shell.

### Migration from nvm

```bash
$ dtvem migrate node

Found 2 nvm installation(s):
  [1] v18.16.0 (~/.nvm/versions/node/v18.16.0)
  [2] v20.0.0  (~/.nvm/versions/node/v20.0.0)

Select versions to migrate: all

Migrating Node.js v18.16.0...
  > Detecting global packages... (typescript, eslint)
  > Installing Node.js v18.16.0...
  > Reinstalling 2 global package(s)...
  v Installed successfully

Remove old nvm installation? [y/N]: y
v Removed Node.js v18.16.0 from nvm
```

### When to Choose Each

**Choose dtvem if:**
- You work on Windows
- Your team has mixed Windows/Mac/Linux
- You want zero shell configuration
- You need Python or other runtimes too

**Choose nvm if:**
- You're Unix-only and committed to it
- You only need Node.js
- You want `.nvmrc` file compatibility

---

## pyenv

[pyenv](https://github.com/pyenv/pyenv) is the standard Python version manager for Unix systems.

| Feature | dtvem | pyenv | pyenv-win |
|---------|-------|-------|-----------|
| **Platform** | All | Unix only | Windows only |
| **Shell integration** | Not needed | Required | Required |
| **Multi-runtime** | Yes | No | No |
| **Same codebase** | Yes | - | No (separate project) |
| **Global package migration** | Yes | No | No |
| **Builds from source** | No (prebuilt) | Yes | No |

### The Windows Problem

pyenv does not support Windows. [pyenv-win](https://github.com/pyenv-win/pyenv-win) exists but:

- Separate codebase, different maintainers
- Different installation process
- Some features missing or behave differently

**dtvem:** Single codebase works identically everywhere.

### Shell Integration

**pyenv requires** shell configuration:

```bash
# ~/.bashrc or ~/.zshrc
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
```

**dtvem requires nothing.** Works immediately in any shell.

### Installation Speed

**pyenv:** Compiles Python from source (can take 10+ minutes).

**dtvem:** Downloads prebuilt binaries (typically under 1 minute).

```bash
# pyenv - compiles from source
pyenv install 3.11.0  # 5-15 minutes

# dtvem - downloads prebuilt
dtvem install python 3.11.0  # ~30 seconds
```

### Migration from pyenv

```bash
$ dtvem migrate python

Found 2 pyenv installation(s):
  [1] 3.10.0 (~/.pyenv/versions/3.10.0)
  [2] 3.11.0 (~/.pyenv/versions/3.11.0)

Select versions to migrate: all

Migrating Python 3.11.0...
  > Detecting global packages... (black, pytest, pylint)
  > Installing Python 3.11.0...
  > Reinstalling 3 global package(s)...
  v Installed successfully
```

### When to Choose Each

**Choose dtvem if:**
- You work on Windows
- Your team has mixed platforms
- You want zero shell configuration
- You prefer prebuilt binaries over compilation

**Choose pyenv if:**
- You're Unix-only
- You need to compile custom Python builds
- You want `.python-version` file compatibility

---

## asdf

[asdf](https://asdf-vm.com/) is a multi-runtime version manager with an extensive plugin ecosystem.

| Feature | dtvem | asdf |
|---------|-------|------|
| **Windows** | First-class | None |
| **macOS/Linux** | Yes | Yes |
| **Shell integration** | Not needed | Required |
| **Runtimes** | 2 (13+ planned) | 500+ plugins |
| **Performance** | Fast (Go binary) | Slow (bash scripts) |
| **Architecture** | Shims | Shell functions |
| **Plugin quality** | Curated, tested | Variable |

### The Windows Problem

asdf has **no Windows support**. From the asdf documentation:

> "asdf is not supported on Windows"

Windows users must use WSL (Windows Subsystem for Linux), which adds complexity and doesn't integrate with native Windows tools.

**dtvem:** Native Windows support, works in cmd.exe and PowerShell.

### Performance

**asdf:** Written in bash, noticeable latency:
- Shell startup: ~120ms overhead
- Command execution: Slow plugin resolution

**dtvem:** Compiled Go binary:
- Shell startup: 0ms (no shell integration)
- Command execution: ~5-10ms (shim reads config)

### Plugin Ecosystem

asdf has 500+ community plugins, but quality varies significantly. Some plugins are abandoned, have inconsistent behavior, or break without warning.

dtvem focuses on quality over quantity:
- 2 runtimes now (Python, Node.js)
- 13+ planned with GitHub issues tracking progress
- All providers tested cross-platform
- Consistent interface via Provider contract

### When to Choose Each

**Choose dtvem if:**
- You need Windows support
- You want zero shell configuration
- You value performance
- You want consistent, tested providers

**Choose asdf if:**
- You're Unix-only and staying that way
- You need obscure/niche tools NOW
- Your team already uses asdf

---

## mise

[mise](https://mise.jdx.dev/) (formerly rtx) is a modern, Rust-based replacement for asdf with additional features like environment variables and task running.

| Feature | dtvem | mise |
|---------|-------|------|
| **Windows** | First-class | Limited (shims only) |
| **Shell integration** | Not needed | Required |
| **Runtimes** | 2 (13+ planned) | 100+ backends |
| **Performance** | Fast (Go) | Very fast (Rust) |
| **Environment vars** | No | Yes |
| **Task runner** | No | Yes |
| **Architecture** | Shims | Shell hooks |

### The Closest Competitor

mise is the most similar tool to dtvem in philosophy - both aim to be modern, fast, multi-runtime version managers. The key differences are:

1. **Windows approach**: dtvem is Windows-first; mise treats Windows as secondary
2. **Shell integration**: dtvem requires none; mise requires shell hooks
3. **Scope**: dtvem focuses on version management; mise adds env vars and tasks

### Windows Support

From mise documentation:
> "While mise runs great in WSL, native Windows is also supported, though via the use of shims"

On Windows, mise loses environment variable management and task runner functionality.

**dtvem:** First-class support from day one, same architecture on all platforms.

### Shell Integration

**mise requires** activation in each shell:

```bash
# bash
eval "$(mise activate bash)"

# zsh
eval "$(mise activate zsh)"

# fish
mise activate fish | source
```

**dtvem requires nothing.** Works immediately after installation.

### Performance

| Scenario | dtvem | mise |
|----------|-------|------|
| Command execution | ~5-10ms | 0ms (PATH pre-set) |
| Directory change | 0ms | ~5-10ms (hook) |
| Shell startup | 0ms | ~14ms |

**Real-world impact:** Both are fast enough that you won't notice.

### When to Choose Each

**Choose dtvem if:**
- Windows is a primary platform
- You want zero shell configuration
- Your team has mixed OS environments
- You prefer simplicity (version management only)

**Choose mise if:**
- You're primarily Unix (macOS/Linux)
- You want env vars and tasks integrated
- You need many runtimes NOW
- You're migrating from asdf

---

## volta

[volta](https://volta.sh/) is a JavaScript toolchain manager focused on Node.js with a shim-based architecture.

| Feature | dtvem | volta |
|---------|-------|-------|
| **Windows** | First-class | Limited |
| **Shell integration** | Not needed | Required (PATH) |
| **Runtimes** | Multiple | Node.js only |
| **Architecture** | Shims | Shims |
| **Project-local** | `.dtvem/runtimes.json` | `package.json` |
| **Yarn/pnpm support** | Via npm | Native |

### Similar Architecture

volta and dtvem share the same core idea: shim-based version management. Both use lightweight executables that intercept commands and route to the correct version.

The key differences:
1. **Scope**: volta is Node.js only; dtvem is multi-runtime
2. **Windows**: dtvem has better Windows support
3. **Shell setup**: dtvem requires none; volta needs PATH configuration

### Version Specification

**volta:** Uses `package.json`:
```json
{
  "volta": {
    "node": "18.16.0",
    "npm": "9.5.0"
  }
}
```

**dtvem:** Uses `.dtvem/runtimes.json`:
```json
{
  "node": "18.16.0"
}
```

volta's approach ties versions to npm projects. dtvem works for any project type.

### When to Choose Each

**Choose dtvem if:**
- You need Python, Ruby, or other runtimes
- You work on Windows
- You want zero shell configuration
- You work on non-Node.js projects

**Choose volta if:**
- You only need Node.js
- You want `package.json`-based version pinning
- You want native yarn/pnpm version management

---

## fnm

[fnm](https://github.com/Schniz/fnm) (Fast Node Manager) is a fast, cross-platform Node.js version manager written in Rust.

| Feature | dtvem | fnm |
|---------|-------|-----|
| **Windows** | First-class | Yes |
| **Shell integration** | Not needed | Required |
| **Runtimes** | Multiple | Node.js only |
| **Performance** | Fast (Go) | Very fast (Rust) |
| **Project-local** | `.dtvem/runtimes.json` | `.nvmrc`, `.node-version` |

### The Most Similar Single-Runtime Tool

fnm is the closest competitor in the Node.js space:
- Cross-platform (including Windows)
- Fast compiled binary
- Modern and actively maintained

The main difference: fnm requires shell integration; dtvem doesn't.

### Shell Integration

**fnm requires** shell setup:

```bash
# bash
eval "$(fnm env)"

# PowerShell
fnm env --use-on-cd | Out-String | Invoke-Expression

# cmd.exe
FOR /f "tokens=*" %i IN ('fnm env') DO CALL %i
```

**dtvem requires nothing.** After `dtvem init`, works in all shells automatically.

### Performance

| Operation | dtvem | fnm |
|-----------|-------|-----|
| Install | Fast | Fast |
| Switch | ~5-10ms | ~1-2ms |
| Shell startup | 0ms | ~5-10ms |

fnm is slightly faster per-command due to Rust optimizations, but dtvem has zero shell startup cost.

### When to Choose Each

**Choose dtvem if:**
- You need Python or other runtimes
- You want zero shell configuration
- You switch between multiple shells
- You value migration tools

**Choose fnm if:**
- You only need Node.js
- Maximum per-command performance matters
- You want `.nvmrc` compatibility
