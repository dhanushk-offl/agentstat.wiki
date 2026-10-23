# Releases and Compatibility

The latest GitHub release when this wiki was prepared is **`v0.1.0`**. Use the [release list](https://github.com/dhanushk-offl/agentstat/releases) and [crates.io](https://crates.io/crates/agentstat) for the current published version. The `main` branch can contain working changes that have not yet been published.

## Published crate versus source

| Choice | Dependency | When to use it |
| --- | --- | --- |
| Published release | `agentstat = "0.1.0"` | Reproducible application dependency for features in that release |
| Local source checkout | `agentstat = { path = "../agentstat", features = ["opencodego"] }` | Test current work such as OpenCode Go before it is released |
| Pinned Git commit | `agentstat = { git = "https://github.com/dhanushk-offl/agentstat", rev = "<commit>" }` | Reproduce a particular source revision |

The [README](https://github.com/dhanushk-offl/agentstat#currently-supported) and [Provider Coverage](https://github.com/dhanushk-offl/agentstat/wiki/Provider-Coverage) describe the current source checkout. The [release tag](https://github.com/dhanushk-offl/agentstat/releases/tag/v0.1.0) is the reference for what `0.1.0` shipped. Feature names in a manifest do not prove that an adapter is implemented or live-verified.

## Platform and behavior

HTTP adapters target Linux, macOS, and Windows. Local CLI probes support Unix. Local credential reading is opt-in and limited to documented files; OS credential stores are not read. The initial `0.1` series has no promised minimum Rust version or backport commitment.

## Release process

Maintainers update `Cargo.toml` and `Cargo.lock`, merge to `main`, then push a version tag matching the package version. GitHub Actions runs validation before crates.io publication and GitHub Release creation. The [release guide](https://github.com/dhanushk-offl/agentstat/blob/main/docs/releasing.md) covers token setup, tag validation, prereleases, and recovery. Users should not need a registry publishing token to install the crate.

For a bug in a release, include the exact crate version; for source behavior, include the commit SHA. See [Issues and Support](https://github.com/dhanushk-offl/agentstat/wiki/Issues-and-Support).
