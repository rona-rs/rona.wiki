# Installation

## Install

Homebrew:
```bash
brew install rona-rs/rona/rona
```

cargo-binstall, which downloads a pre-built binary instead of compiling:
```bash
cargo binstall rona
```

Cargo, which compiles from source:
```bash
cargo install rona
```

From source:
```bash
git clone https://github.com/rona-rs/rona.git
cd rona
cargo build --release
```

Pre-built binaries are published for `x86_64-unknown-linux-gnu`, `x86_64-unknown-linux-musl`, `aarch64-unknown-linux-gnu`, `x86_64-apple-darwin`, and `aarch64-apple-darwin`. The musl build is the static one that Alpine and other musl distributions need. On any other target, Windows included, `cargo binstall` compiles from source, exactly like `cargo install`.

## Setup

Initialize with your editor:
```bash
rona init vim
rona init zed
rona init "code --wait"
```

Add shell completion (optional):
```bash
rona completion fish > ~/.config/fish/completions/rona.fish
rona completion bash >> ~/.bashrc
rona completion zsh >> ~/.zshrc
```

Verify:
```bash
rona --version
``` 