This page outlines planned features and future direction for dtvem.

All items are tracked as [GitHub Issues](https://github.com/dtvem/dtvem/issues).

## Current Status

| Feature | Status |
|---------|--------|
| Python provider | Complete |
| Node.js provider | Complete |
| Ruby provider | Complete |
| Migration (nvm, pyenv, rbenv) | Complete |
| Auto-install | Complete |
| System fallback | Complete |
| Cross-platform (Win/Mac/Linux) | Complete |
| Documentation website | Complete |

## Phase 1: Additional Runtimes

High-priority runtime providers to expand dtvem's coverage.

| Runtime | Issue | Priority | Notes |
|---------|-------|----------|-------|
| Go | [#38](https://github.com/dtvem/dtvem/issues/38) | High | gvm doesn't support Windows |
| Rust | [#39](https://github.com/dtvem/dtvem/issues/39) | Medium | rustup works well already |
| Java/JDK | [#40](https://github.com/dtvem/dtvem/issues/40) | High | sdkman requires WSL on Windows |
| .NET SDK | [#41](https://github.com/dtvem/dtvem/issues/41) | High | No version manager exists |
| PHP | [#47](https://github.com/dtvem/dtvem/issues/47) | High | Major pain point on Windows |
| Elixir | [#51](https://github.com/dtvem/dtvem/issues/51) | Medium | kiex doesn't support Windows |
| R | [#52](https://github.com/dtvem/dtvem/issues/52) | Medium | Limited version management options |

## Phase 1: DevOps Tools

Version management for infrastructure tools.

| Tool | Issue | Notes |
|------|-------|-------|
| Terraform | [#48](https://github.com/dtvem/dtvem/issues/48) | tfenv is Unix-only |
| kubectl | [#49](https://github.com/dtvem/dtvem/issues/49) | Unified DevOps tooling |
| Helm | [#50](https://github.com/dtvem/dtvem/issues/50) | Unified DevOps tooling |

## Phase 1: Developer Experience

Improvements to usability and developer experience.

| Feature | Issue | Notes |
|---------|-------|-------|
| Shell completion (Bash) | [#43](https://github.com/dtvem/dtvem/issues/43) | Good first issue |
| Shell completion (Zsh) | [#44](https://github.com/dtvem/dtvem/issues/44) | Good first issue |
| Shell completion (PowerShell) | [#45](https://github.com/dtvem/dtvem/issues/45) | Good first issue |
| Shell completion (Fish) | [#46](https://github.com/dtvem/dtvem/issues/46) | Good first issue |
| Configuration commands | [#16](https://github.com/dtvem/dtvem/issues/16) | get/set/list settings |
| Error handling improvements | [#12](https://github.com/dtvem/dtvem/issues/12) | Better messages |
| List command enhancements | [#8](https://github.com/dtvem/dtvem/issues/8) | Indicators, colors |

## Phase 1: Infrastructure

Core improvements and infrastructure.

| Feature | Issue | Notes |
|---------|-------|-------|
| Caching system | [#15](https://github.com/dtvem/dtvem/issues/15) | Version lists, downloads |
| Integration tests | [#18](https://github.com/dtvem/dtvem/issues/18) | Full workflow testing |
| Provider documentation | [#17](https://github.com/dtvem/dtvem/issues/17) | Guide for new providers |
| Performance optimizations | [#19](https://github.com/dtvem/dtvem/issues/19) | Parallel downloads, smaller binary |

## Phase 1: Migration Enhancements

| Feature | Issue | Notes |
|---------|-------|-------|
| Upgrade system | [#11](https://github.com/dtvem/dtvem/issues/11) | Self-update capability |
| Config preservation | [#9](https://github.com/dtvem/dtvem/issues/9) | Settings migration |
| Cleanup improvements | [#10](https://github.com/dtvem/dtvem/issues/10) | Better version manager cleanup |

## Recently Completed

| Feature | Issue/PR | Notes |
|---------|----------|-------|
| npm scripts for development | [#20](https://github.com/dtvem/dtvem/issues/20), [#84](https://github.com/dtvem/dtvem/pull/84) | format, lint, test, build, install, clean, check |
| Enhanced release notes | [#76](https://github.com/dtvem/dtvem/issues/76), [#77](https://github.com/dtvem/dtvem/pull/77)-[#82](https://github.com/dtvem/dtvem/pull/82) | Categorization, /release-note, /skip-changelog |
| Preview changelog workflow | [#77](https://github.com/dtvem/dtvem/pull/77) | On-demand release notes preview |
| Shared changelog workflow | [#83](https://github.com/dtvem/dtvem/pull/83) | Reusable across org repos |

## Phase 2: Future Features

Longer-term features under consideration.

| Feature | Issue | Notes |
|---------|-------|-------|
| External plugin support | [#21](https://github.com/dtvem/dtvem/issues/21) | Community providers |
| Web UI | [#22](https://github.com/dtvem/dtvem/issues/22) | Browser-based management |
| Team features | [#23](https://github.com/dtvem/dtvem/issues/23) | Lock files, shared config |
| Advanced features | [#24](https://github.com/dtvem/dtvem/issues/24) | Aliasing, Docker, conflicts |
| Documentation website | [#42](https://github.com/dtvem/dtvem/issues/42) | Complete: [dtvem.io](https://dtvem.io) |

## Design Philosophy

As dtvem grows, these principles guide development:

1. **Windows First-Class**: Every feature must work on Windows
2. **No Shell Integration**: Shim architecture preserved
3. **Quality Over Quantity**: Fewer runtimes, all working perfectly
4. **Simplicity**: Version management only, not a do-everything tool
5. **Cross-Platform Parity**: Identical behavior everywhere

## Contributing

Want to help? Great areas to contribute:

- **Good First Issues**: Shell completion (#43-46), list enhancements (#8)
- **Runtime Providers**: Go, Java, PHP, .NET (if you have domain expertise)
- **Documentation**: Guides, examples, tutorials
- **Testing**: Integration tests, cross-platform testing

See [Contributing Guidelines](https://github.com/dtvem/dtvem/blob/main/CONTRIBUTING.md) for details.

## Stay Updated

- Watch the [GitHub repository](https://github.com/dtvem/dtvem)
- Follow releases for new features
- Check issues for current progress
