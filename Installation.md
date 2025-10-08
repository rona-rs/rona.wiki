# Installation Guide

This guide will help you install Rona on your system.

## Prerequisites

- Rust 2021 edition or later
- Git 2.0 or later

## Installation Methods

### Using Homebrew (Recommended)

The easiest way to install Rona on macOS and Linux is via Homebrew:

```bash
brew install rona-rs/rona/rona
```

Or, if you prefer to tap explicitly:

```bash
brew tap rona-rs/rona
brew install rona
```

### Using Cargo

Alternatively, you can install via Cargo:

```bash
cargo install rona
```

### Building from Source

1. Clone the repository:
```bash
git clone https://github.com/tomPlanche/rona.git
cd rona
```

2. Build the project:
```bash
cargo build --release
```

3. The binary will be available at `target/release/rona`

## Initial Setup

After installation, you need to initialize Rona with your preferred editor:

```bash
# Initialize with Vim
rona init vim

# Initialize with Zed
rona init zed

# Initialize with default editor (nano)
rona init

# Initialize with VS Code (waits for editor to close)
rona init "code --wait"
```

## Shell Completion

Rona supports auto-completion for multiple shells. To set up shell completion:

### Fish Shell
```bash
rona completion fish > ~/.config/fish/completions/rona.fish
```

### Bash
```bash
rona completion bash >> ~/.bashrc
source ~/.bashrc
```

### Zsh
```bash
rona completion zsh >> ~/.zshrc
```

### PowerShell
```powershell
rona completion powershell | Out-File -Append $PROFILE
```

## Verification

To verify your installation, run:

```bash
rona --version
```

## Configuration Notes

### Config File Locations

Rona supports multiple configuration locations:
- **Project-level:** `.rona.toml` in your project root
- **Global:** `~/.config/rona.toml`
- **Legacy (backward compatible):** `~/.config/rona/config.toml`

Configuration files use TOML format and can customize:
- Editor preferences
- Commit types
- Commit message templates

See the [Usage Guide](Usage-Guide#configuration) for detailed configuration examples.

## Next Steps

- Check out the [Features](Features) page to learn about Rona's capabilities
- Read the [Usage Guide](Usage-Guide) to get started with Rona
- Explore the [Command Reference](Command-Reference) for detailed command information 