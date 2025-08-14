# Command Reference

This page provides a comprehensive reference for all Rona commands and their options.

## Core Commands

### `add-with-exclude` (`-a`)

Add files to Git staging while excluding specified patterns.

```bash
rona add-with-exclude <pattern(s)>
# or
rona -a <pattern(s)>
```

**Example:**
```bash
rona -a "*.rs" "*.tmp"  # Exclude Rust and temporary files
```

### `commit` (`-c`)

Commit changes using prepared message.

```bash
rona commit [OPTIONS] [extra args]
# or
rona -c [-p | --push] [-u | --unsigned] [--dry-run] [extra args]
```

Default behavior:
- Automatically detects GPG availability and signs commits if possible.
  - Use `-u`/`--unsigned` to explicitly disable signing.

Examples:
```bash
# Auto-detected signing (default behavior)
rona -c

# Explicitly unsigned commit
rona -c -u

# Commit and push (with auto-detected signing)
rona -c -p

# Explicitly unsigned commit with push
rona -c -u -p

# Preview (dry run) what would be committed
rona -c --dry-run
```

### `completion`

Generate shell completion scripts.

```bash
rona completion <shell>
```

**Supported shells:** `bash`, `fish`, `zsh`, `powershell`

**Example:**
```bash
rona completion fish > ~/.config/fish/completions/rona.fish
```

### `generate` (`-g`)

Generate or update commit message template.

```bash
rona generate [--interactive]
# or
rona -g [-i | --interactive]
```

**Features:**
- Creates `commit_message.md` and `.commitignore`
- Interactive commit type selection
- Automatic file change tracking
- **Interactive mode:** Input commit message directly in terminal (`-i` flag)
- **Editor mode:** Opens in configured editor (default behavior)

**Examples:**
```bash
# Standard mode: Opens commit type selector, then editor
rona -g

# Interactive mode: Input message directly in terminal
rona -g -i
```

Interactive mode details (`-g -i`):
- Shows the commit type selector (using configured types or defaults)
- Prompts once for a single commit message
- Generates a clean format like: `[commit_nb] (type on branch) message`
- Saves directly to `commit_message.md` without file details

### `init` (`-i`)

Initialize Rona configuration.

```bash
rona init [editor]  # Any command-line editor (default: nano). Examples: vim, zed, "code --wait"
```

### `list-status` (`-l`)

Display repository status (primarily for shell completion).

```bash
rona list-status
# or
rona -l
```

### `push` (`-p`)

Push committed changes to remote repository.

```bash
rona push [extra args]
# or
rona -p [extra args]
```

### `set-editor` (`-s`)

Set the default editor for commit messages.

```bash
rona set-editor <editor>  # Any command-line editor (vim, zed, "code --wait", etc.)
```

### `help` (`-h`)

Display help information.

```bash
rona help
# or
rona -h
```

## Command Options

### Global Options

- `--version`: Display version information
- `--verbose`: Enable verbose output
- `--debug`: Enable debug mode
- `--no-color`: Disable colored output

### Commit Options

- `--no-verify`: Skip pre-commit hooks
- `--amend`: Amend the previous commit
- `--no-edit`: Use the previous commit message
- `--signoff`: Add Signed-off-by line

### Push Options

- `--force`: Force push changes
- `--no-verify`: Skip pre-push hooks
- `--tags`: Push tags
- `--all`: Push all branches

## Command Combinations

### Common Workflows

1. **Quick Commit and Push:**
```bash
rona -a "src/" -g -c -p
```

2. **Interactive Commit:**
```bash
rona -a "*.rs" -g -i -c
```

3. **Force Push:**
```bash
rona -c -p --force
```

4. **Amend Commit:**
```bash
rona -c --amend
```

## Environment Variables

- `RONA_EDITOR`: Set default editor
- `RONA_NO_COLOR`: Disable colored output
- `RONA_DEBUG`: Enable debug mode

## Configuration Files

- `commit_message.md`: Commit message template
- `.commitignore`: File patterns to ignore
- `.rona.toml` (project) or `~/.config/rona.toml` (user): Rona configuration file

## Next Steps

- Check the [Usage Guide](Usage-Guide) for practical examples
- Set up [Shell Integration](Shell-Integration) for your preferred shell
- Visit the [FAQ](FAQ) for common questions and answers 