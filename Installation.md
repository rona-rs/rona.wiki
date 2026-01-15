# Installation

## Install

Homebrew:
```bash
brew install rona-rs/rona/rona
```

Cargo:
```bash
cargo install rona
```

From source:
```bash
git clone https://github.com/rona-rs/rona.git
cd rona
cargo build --release
```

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