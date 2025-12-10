## Quick Install (Recommended)

### Windows (PowerShell)

```powershell
irm https://github.com/dtvem/dtvem/releases/latest/download/install.ps1 | iex
```

### macOS / Linux

```bash
curl -fsSL https://github.com/dtvem/dtvem/releases/latest/download/install.sh | bash
```

The installer will:
1. Download the latest release for your platform
2. Install to `~/.dtvem/bin`
3. Add `~/.dtvem/bin` and `~/.dtvem/shims` to your PATH
4. Run `dtvem init` to complete setup

## Manual Installation

### 1. Download

Download the appropriate binary from [GitHub Releases](https://github.com/dtvem/dtvem/releases/latest):

| Platform | File |
|----------|------|
| Windows (x64) | `dtvem-X.X.X-windows-amd64.zip` |
| Windows (ARM64) | `dtvem-X.X.X-windows-arm64.zip` |
| macOS Intel | `dtvem-X.X.X-macos-amd64.tar.gz` |
| macOS Apple Silicon | `dtvem-X.X.X-macos-arm64.tar.gz` |
| Linux (x64) | `dtvem-X.X.X-linux-amd64.tar.gz` |

### 2. Extract

**Windows:**
```powershell
Expand-Archive dtvem-X.X.X-windows-amd64.zip -DestinationPath $HOME\.dtvem\bin
```

**macOS / Linux:**
```bash
mkdir -p ~/.dtvem/bin
tar -xzf dtvem-X.X.X-*.tar.gz -C ~/.dtvem/bin
```

### 3. Initialize

```bash
dtvem init
```

This configures PATH automatically for your platform and shell.

## Building from Source

Requires Go 1.23+.

```bash
# Clone
git clone https://github.com/dtvem/dtvem.git
cd dtvem

# Build using npm (recommended)
npm install
npm run build

# Or build directly with Go
go build -o dist/dtvem.exe ./src
go build -o dist/dtvem-shim.exe ./src/cmd/shim

# Initialize
./dist/dtvem.exe init
```

For cross-platform builds:
```bash
GOOS=linux GOARCH=amd64 go build -o dist/dtvem ./src
GOOS=darwin GOARCH=arm64 go build -o dist/dtvem ./src
GOOS=windows GOARCH=amd64 go build -o dist/dtvem.exe ./src
```

## Manual PATH Configuration

If you prefer to configure PATH manually instead of using `dtvem init`:

### Windows (PowerShell)

```powershell
# Add dtvem binary directory
[Environment]::SetEnvironmentVariable("Path", "$HOME\.dtvem\bin;" + $env:Path, "User")

# Add shims directory
[Environment]::SetEnvironmentVariable("Path", "$HOME\.dtvem\shims;" + $env:Path, "User")
```

Restart your terminal after running these commands.

### macOS / Linux (bash/zsh)

Add to `~/.bashrc`, `~/.zshrc`, or equivalent:

```bash
export PATH="$HOME/.dtvem/bin:$HOME/.dtvem/shims:$PATH"
```

Then reload:
```bash
source ~/.bashrc  # or ~/.zshrc
```

**Important:** Both directories must be at the **beginning** of PATH to ensure dtvem-managed versions take precedence over system installations.

## Verifying Installation

```bash
dtvem version
```

Expected output:
```
dtvem version X.X.X
```

## Directory Structure

After installation:

```
~/.dtvem/
├── bin/           # dtvem executables
├── shims/         # Runtime shims (python, node, etc.)
├── versions/      # Installed runtimes
└── config/        # Global configuration
```

## Uninstalling

1. Remove the dtvem directory:
   - Windows: `Remove-Item -Recurse $HOME\.dtvem`
   - Unix: `rm -rf ~/.dtvem`

2. Remove PATH entries added during installation

## Troubleshooting

### Command not found after installation

Ensure PATH is configured correctly:
```bash
echo $PATH | tr ':' '\n' | head -5
```

The first entries should include `~/.dtvem/bin` and `~/.dtvem/shims`.

### Permission denied (Unix)

Ensure the binaries are executable:
```bash
chmod +x ~/.dtvem/bin/dtvem
chmod +x ~/.dtvem/bin/dtvem-shim
```

### Windows Execution Policy

If PowerShell blocks the install script:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Next Steps

- [Quick Start](Quick-Start) - Get started with dtvem
- [Commands](Commands) - Full command reference
- [Migration](Migration) - Import from nvm, pyenv, etc.
