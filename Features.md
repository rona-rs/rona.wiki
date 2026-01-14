# Features

Rona comes with a rich set of features designed to enhance your Git workflow. Here's a comprehensive overview of what Rona offers.

## Core Features

### Intelligent File Staging

- Pattern-based file exclusion
- Support for multiple exclusion patterns
- Directory-based staging
- Smart file tracking

```bash
# Exclude Rust files
rona -a "*.rs"

# Exclude multiple file types
rona -a "*.rs" "*.tmp" "*.log"

# Exclude directories
rona -a "target/" "node_modules/"
```

### Structured Commit Messages

- Interactive commit type selection
- Automatic file change tracking
- Commit message templates
- Support for conventional commits
- Auto-detected GPG commit signing by default (can be disabled with `--unsigned`)
- Auto-confirm commits with `--yes` flag
- Copy commit message to clipboard with `--copy` flag

```bash
# Generate commit message template
rona -g

# Interactive mode
rona -g -i

# Commit with auto-confirmation
rona -c -y

# Copy commit message to clipboard
rona -c --copy
```

### Streamlined Push Operations

- One-command commit and push
- Branch management
- Remote repository handling
- Push verification

```bash
# Commit and push in one command
rona -c -p

# Push to specific branch
rona -c -p origin main
```

### Branch Synchronization

- Automated branch synchronization workflow
- Support for both merge and rebase strategies
- Pull latest changes from source branch
- Create new branches before syncing
- Safe operations with dry-run mode

```bash
# Sync current branch with main
rona sync

# Sync using rebase instead of merge
rona sync -r

# Sync from a different source branch
rona sync -b develop

# Create a new branch and sync
rona sync -n feature/new-work

# Preview sync operations
rona sync --dry-run
```

### Interactive Commit Type Selection

- Predefined commit types (defaults)
- Custom commit type support via configuration
- Type-based message templates
- Commit type validation

Default commit types:
- feat: New feature
- fix: Bug fix
- docs: Documentation changes
- test: Adding or modifying tests
- chore: Maintenance tasks

Additional types (such as `style`, `refactor`) can be enabled by configuring them in `.rona.toml` or `~/.config/rona.toml`.

### Template Configuration

- Customizable commit message templates
- Support for multiple template variables
- Flexible formatting options
- Per-project or global templates

Available template variables:
- `{commit_number}` - Incremental commit number
- `{commit_type}` - Selected commit type (feat, fix, etc.)
- `{branch_name}` - Current branch name
- `{message}` - Your commit message
- `{date}` - Current date (YYYY-MM-DD)
- `{time}` - Current time (HH:MM:SS)
- `{author}` - Git author name
- `{email}` - Git author email

Conditional blocks:
- `{?variable}content{/variable}` - Content renders only when variable is non-empty
- Prevents empty brackets or placeholder text for optional variables
- Example: `{?commit_number}[{commit_number}] {/commit_number}` renders `[5] ` when commit_number exists, or nothing when using `-n` flag

Example templates:
```toml
# Default template
template = "[{commit_number}] ({commit_type} on {branch_name}) {message}"

# With conditional blocks (cleaner when using -n flag)
template = "{?commit_number}[{commit_number}] {/commit_number}({commit_type} on {branch_name}) {message}"

# Simple format
template = "{commit_type}: {message}"

# With timestamp
template = "[{date}] {commit_type}: {message}"

# With author info
template = "{commit_type}: {message} by {author}"

# Complex template with multiple conditionals
template = "{?commit_number}[{commit_number}] {/commit_number}{commit_type}{?branch_name} on {branch_name}{/branch_name}: {message}"
```

### Multi-Shell Completion

- Bash completion
- Fish shell completion
- Zsh completion
- PowerShell completion
- Context-aware suggestions
- Command and flag completion

## Advanced Features

### Git Integration

- Seamless Git command integration
- Git status tracking
- Branch management
- Remote repository handling

### Configuration Management

- Easy configuration file creation with `config` command
- Support for both local (.rona.toml) and global (~/.config/rona.toml) configuration
- Configuration file discovery with `which-config` command
- Display effective configuration values
- Custom editor support
- Custom commit types
- Template configuration
- Project-level and global settings
- Backward compatibility with old config paths
- Automatic directory creation for configuration files

```bash
# Create local project config
rona config local

# Create global user config
rona config global

# Check which config file is being used
rona which-config

# Show effective configuration values
rona which-config --show-effective
```

### Development Tools

- Verbose mode (`-v` flag) for detailed operation tracking
- Dry-run mode (`--dry-run`) for previewing operations
- Configuration debugging with `which-config`
- Effective configuration value inspection
- Custom configuration file support
- Comprehensive error handling
- Auto-confirmation mode for CI/CD (`--yes` flag)

```bash
# Verbose mode for debugging
rona -v -c -p

# Dry-run to preview operations
rona -c --dry-run

# Check active configuration
rona which-config --show-effective

# Use custom config file
rona --config ./custom.toml -g
```

## Use Cases

### Feature Development
```bash
git checkout -b feature/new-feature
rona -a "src/" "tests/"
rona -g  # Select 'feat' type
rona -c -p
```

### Bug Fixes
```bash
git checkout -b fix/bug-description
rona -a "src/"
rona -g  # Select 'fix' type
rona -c -p
```

### Code Cleanup
```bash
git checkout -b chore/cleanup
rona -a "src/" -e "*.rs"
rona -g  # Select 'chore' type
rona -c -p
```

### Testing
```bash
git checkout -b test/add-tests
rona -a "tests/"
rona -g  # Select 'test' type
rona -c -p
```

## Next Steps

- Learn how to use these features in the [Usage Guide](Usage-Guide)
- Check the [Command Reference](Command-Reference) for detailed command information
- Set up [Shell Integration](Shell-Integration) for your preferred shell 