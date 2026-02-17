# Rona

CLI tool to streamline your Git workflow with smart file staging, commit message generation, and branch synchronization.

## Architecture

### Git Operations: git2 vs Command

Rona uses the [git2](https://crates.io/crates/git2) library (libgit2 bindings) for most Git operations, providing better error handling, no dependency on the `git` CLI being installed, and avoidance of path/shell issues.

**Operations using git2 (library):**
- Repository discovery and path resolution
- Status and file staging
- Branch info, switching, and creation
- Commit creation (both unsigned and GPG-signed)
- Git config reading (author info, signing keys, default branch)
- Commit counting and history walking

**Operations using `std::process::Command` (CLI):**
- **Push** -- git2's push requires complex `RemoteCallbacks` for SSH/HTTP authentication
- **Pull** -- No direct pull API in git2; would need fetch (with auth callbacks) + merge
- **Merge / Rebase** -- git2's low-level APIs require manual conflict resolution and commit iteration
- **GPG signing checks** -- These run the `gpg` binary, not git

For GPG-signed commits, Rona uses a hybrid approach: git2's `commit_create_buffer` generates the commit content, the `gpg` CLI signs it, and git2's `commit_signed` stores the result.

## Development

### Requirements
- Rust 2021 edition or later
- Git 2.0 or later (only needed for push, pull, merge, rebase operations)

### Building from Source

```bash
git clone https://github.com/rona-rs/rona.git
cd rona
cargo build --release
```

## Quick Links

- [Installation](Installation)
- [Usage Guide](Usage-Guide)
- [Contributing](Contributing)

## Support

[GitHub Issues](https://github.com/rona-rs/rona/issues)

## License

Apache 2.0 or MIT
