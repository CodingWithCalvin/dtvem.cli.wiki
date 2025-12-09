- [Why doesn't dtvem support version aliases like "latest" or "lts"?](#version-aliases)
- [Why does the Provider interface have 19 methods?](#provider-interface)
- [Why doesn't migration auto-delete old installations?](#migration-cleanup)
- [Can global vs local config cause confusion?](#config-hierarchy)
- [Is there overhead from the shim on every command?](#shim-overhead)
- [Why no caching for version lists?](#version-caching)
- [Will shims feel foreign to Unix users?](#shims-unix)
- [Could PATH configuration conflict with existing setups?](#path-conflicts)
- [Do auto-install prompts interrupt workflows?](#auto-install)
- [Why only 2 runtimes (Node.js, Python) right now?](#runtime-count)
- [How do I handle team/shared configuration?](#team-config)

---

<a id="version-aliases"></a>
**Why doesn't dtvem support version aliases like "latest" or "lts"?**

Explicit version pinning is intentional. "latest" and "lts" are moving targets that break reproducibility. When you specify `node: 18.16.0`, you get exactly that version on every machine. This ensures consistent behavior across your team and CI/CD pipelines.

<a id="provider-interface"></a>
**Why does the Provider interface have 19 methods?**

The 19 methods represent the complete contract needed for a fully-featured runtime provider. Many methods have straightforward implementations (e.g., `Name()`, `DisplayName()`, `Shims()`). This comprehensive interface ensures every provider delivers the same user experience - consistent behavior across Python, Node.js, and future runtimes.

<a id="migration-cleanup"></a>
**Why doesn't migration auto-delete old installations?**

This is a deliberate safety choice. Automatically deleting user files (nvm, pyenv installations) without explicit consent would be destructive and could break other workflows. The migration system prompts you, letting you decide. You may want to keep old installations as fallbacks during transition.

<a id="config-hierarchy"></a>
**Can global vs local config cause confusion?**

The hierarchy (local → global → system) is standard and documented. Run `dtvem current` to see exactly which version is active and why. This model matches git config, npm, and other tools developers already use.

<a id="shim-overhead"></a>
**Is there overhead from the shim on every command?**

Shim overhead is minimal - a small Go binary reading a JSON file. Startup time is dominated by the actual runtime (Python, Node) not the shim. This is the same trade-off rbenv, nodenv, and other shim-based tools make successfully.

<a id="version-caching"></a>
**Why no caching for version lists?**

Downloads are cached in `~/.dtvem/versions/` - installed versions persist. Version listing queries the source directly to ensure accuracy. Stale caches cause confusion when new versions are released. If performance becomes an issue, caching can be added with appropriate invalidation.

<a id="shims-unix"></a>
**Will shims feel foreign to Unix users?**

Shims are well-established on Unix - rbenv, nodenv, and pyenv all use them. The innovation here is making shims work seamlessly on Windows where they've historically been problematic. Unix users will find the experience familiar.

<a id="path-conflicts"></a>
**Could PATH configuration conflict with existing setups?**

`dtvem init` checks for existing PATH entries and prompts before making changes. You see exactly what will change and can decline. The order (dtvem bin → shims → existing PATH) ensures dtvem-managed versions take precedence without removing existing tools.

<a id="auto-install"></a>
**Do auto-install prompts interrupt workflows?**

The prompt only appears when a requested version is missing - an error would occur anyway. The prompt offers a solution rather than just failing. For non-interactive use (CI/CD), set `DTVEM_AUTO_INSTALL=false` to disable prompts entirely.

<a id="runtime-count"></a>
**Why only 2 runtimes (Node.js, Python) right now?**

This is intentional MVP scoping. Node.js and Python cover the vast majority of developer workflows. By focusing on two runtimes first, we validate the architecture before expanding. The Provider interface is designed for extensibility - adding new runtimes is tracked in [GitHub Issues](https://github.com/dtvem/dtvem/issues).

<a id="team-config"></a>
**How do I handle team/shared configuration?**

Commit `.dtvem/runtimes.json` to your git repository. Team members checking out the repo get consistent versions automatically. Use `dtvem freeze` to create a local config from your global versions.
