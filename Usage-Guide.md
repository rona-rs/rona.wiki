# Usage Guide

This guide will help you get started with Rona and show you how to use its features effectively in your daily workflow.

## Basic Workflow

### 1. Initialize Rona

First, initialize Rona with your preferred editor:

```bash
# Initialize with Vim
rona init vim

# Initialize with Zed
rona init zed

# Initialize with default editor (nano)
rona init
```

### 2. Stage Files

Use the `-a` flag to stage files while excluding specific patterns:

```bash
# Exclude Rust files
rona -a "*.rs"

# Exclude multiple file types
rona -a "*.rs" "*.tmp" "*.log"

# Exclude directories
rona -a "target/" "node_modules/"

# Exclude files with specific patterns
rona -a "test_*.rs" "*.test.js"
```

### 3. Generate Commit Message

Create and edit your commit message:

```bash
# Generate commit message template (opens editor)
rona -g

# Interactive mode (input directly in terminal)
rona -g -i

# Without commit number
rona -g -n

# Interactive mode without commit number
rona -g -i -n

# Preview what would be generated
rona -g --dry-run
```

This will:
1. Open an interactive commit type selector
2. Create/update commit_message.md
3. Either open your configured editor (default) or prompt for simple input (-i)

**Interactive mode details (`-g -i`):**
- Prompts for a single commit message after you select a type
- Produces a formatted message using your configured template
- Default format: `[commit_nb] (type on branch) message`
- Saves directly to `commit_message.md` without listing file details

**No commit number mode (`-g -n`):**
- Excludes the commit number from the message
- Useful for projects that don't need commit tracking
- Works with both editor and interactive modes

### 4. Commit and Push

Commit your changes and push to the remote repository:

```bash
# Commit with the prepared message
rona -c

# Commit and push in one command
rona -c -p

# Auto-confirm commit without prompting
rona -c -y

# Copy commit message to clipboard
rona -c --copy

# Commit with additional Git arguments
rona -c --no-verify

# Create an unsigned commit (explicitly disable signing)
rona -c -u
# or
rona -c --unsigned

# Unsigned commit with push
rona -c -u -p

# Preview (dry run) what would be committed
rona -c --dry-run

# Verbose output showing detailed operations
rona -v -c -p
```

Notes:
- By default, Rona auto-detects GPG availability and signs commits if possible. Use `-u`/`--unsigned` to disable signing explicitly.
- The `--yes` flag skips confirmation prompts, useful for CI/CD workflows.
- The `--copy` flag copies the commit message to your clipboard for reuse.

## Advanced Usage

### Verbose Mode

Enable verbose output to see detailed operation information:

```bash
# Verbose mode with any command
rona -v -c -p

# Verbose sync operation
rona -v sync -r

# Verbose file staging
rona -v -a "src/"
```

Verbose mode is useful for:
- Debugging unexpected behavior
- Understanding what operations are being performed
- Troubleshooting configuration issues
- CI/CD pipeline debugging

### Custom Configuration Files

Use a custom configuration file instead of the default locations:

```bash
# Use a custom config file
rona --config /path/to/custom.toml -g

# Combine with other commands
rona --config ./team-config.toml -c -p

# Use with verbose mode for debugging
rona -v --config ./custom.toml -g
```

This is useful for:
- Team-specific configuration templates
- Testing different configurations
- CI/CD environments with specific settings
- Multi-project workflows with different requirements

### Working with Multiple Branches

#### Traditional Workflow

```bash
# Create and switch to a new feature branch
git checkout -b feature/new-feature
rona -a "*.rs"
rona -g
rona -c -p

# Switch back to main and merge
git checkout main
git merge feature/new-feature
```

#### Using the Sync Command

The `sync` command streamlines branch synchronization:

```bash
# Keep your feature branch up to date with main
git checkout feature/my-feature
rona sync

# Sync using rebase for cleaner history
rona sync -r

# Sync from a different source branch (e.g., develop)
rona sync -b develop

# Create a new feature branch already synced with main
rona sync -n feature/new-feature

# Preview what sync will do before executing
rona sync --dry-run

# Verbose output to see each operation
rona sync -v
```

#### Complete Feature Development with Sync

```bash
# Start a new feature with latest main changes
rona sync -n feature/auth-system

# Work on your feature
rona -a "src/"
rona -g -i
rona -c -p

# Later, sync with main to get latest updates
rona sync

# If you prefer rebase to maintain linear history
rona sync -r

# When done, merge back to main
git checkout main
git merge feature/auth-system
```

#### Multi-Branch Development Workflow

```bash
# Working on a feature branch, need to sync with develop
git checkout feature/payment-system
rona sync -b develop -r

# Start another feature from develop
rona sync -n feature/notifications -b develop

# Keep both features updated
git checkout feature/payment-system
rona sync -b develop

git checkout feature/notifications
rona sync -b develop
```

### Handling Large Changes

```bash
# Stage specific directories
rona -a "src/" "tests/"

# Exclude test files while staging
rona -a "src/" -e "test_*.rs"

# Stage everything except specific patterns
rona -a "*" -e "*.log" "*.tmp"
```

### Using with CI/CD

```bash
# In your CI pipeline
rona init
rona -a "*"
rona -g -i  # Use interactive mode
rona -c -y -p --no-verify  # Auto-confirm and skip hooks

# With verbose logging for debugging
rona -v -c -y -p

# Using custom config for CI environment
rona --config .rona-ci.toml -g -i
rona --config .rona-ci.toml -c -y -p
```

## Common Use Cases

### Feature Development

```bash
# Start new feature
git checkout -b feature/new-feature
rona -a "src/" "tests/"
rona -g  # Select 'feat' type
rona -c -p
```

### Bug Fixes

```bash
# Fix a bug
git checkout -b fix/bug-description
rona -a "src/"
rona -g  # Select 'fix' type
rona -c -p
```

### Code Cleanup

```bash
# Clean up code
git checkout -b chore/cleanup
rona -a "src/" -e "*.rs"
rona -g  # Select 'chore' type
rona -c -p
```

### Testing

```bash
# Add tests
git checkout -b test/add-tests
rona -a "tests/"
rona -g  # Select 'test' type
rona -c -p
```

### Quick Commits (Interactive Mode)

```bash
# Fast workflow without opening editor
rona -a "src/"
rona -g -i  # Select type and input message directly
rona -c -p
```

### Reusing Commit Messages

```bash
# Copy commit message to clipboard for later use
rona -g -i
rona -c --copy  # Message is now in clipboard

# Auto-confirm commits without prompts
rona -c -y -p  # Useful for scripts and automation
```

### Debugging Configuration

```bash
# Check which config is being used
rona which-config

# See effective configuration values
rona which-config --show-effective

# Debug with verbose mode
rona -v -g
rona -v -c -p
```

## Configuration

### Creating Configuration Files

Rona provides a convenient `config` command to create configuration files:

```bash
# Create local project configuration (.rona.toml)
rona config local

# Create global user configuration (~/.config/rona.toml)
rona config global

# Preview what would be created
rona config local --dry-run
```

The `config` command will:
- Create a configuration file with default settings
- Set up the proper directory structure (creates ~/.config if needed for global config)
- Notify you if a config file already exists
- Provide a template you can customize with your preferred settings

Once created, you can manually edit these files or use `rona set-editor <editor>` to change your editor preference.

### Checking Active Configuration

Use the `which-config` command to verify which configuration file is being used:

```bash
# See which config file is active
rona which-config

# View the effective configuration values
rona which-config --show-effective

# Check configuration for a specific path
rona which-config --path /path/to/project
```

This is helpful when:
- Debugging why certain settings aren't taking effect
- Verifying configuration precedence (local vs global)
- Troubleshooting configuration-related issues

### Template Customization

Rona supports customizable commit message templates in your `.rona.toml` or `~/.config/rona.toml`:

```toml
# Custom template with variables
template = "[{commit_number}] ({commit_type} on {branch_name}) {message}"

# Or use a simpler format
template = "{commit_type}: {message}"

# Include date/time
template = "[{date} {time}] {commit_type}: {message}"

# Include author information
template = "{commit_type}: {message} by {author} <{email}>"
```

**Available template variables:**
- `{commit_number}` - Incremental commit number
- `{commit_type}` - Selected commit type (feat, fix, etc.)
- `{branch_name}` - Current branch name
- `{message}` - Your commit message
- `{date}` - Current date (YYYY-MM-DD)
- `{time}` - Current time (HH:MM:SS)
- `{author}` - Git author name
- `{email}` - Git author email

**Conditional blocks:**
```toml
# Syntax: {?variable}content{/variable}
# Content renders only when variable is non-empty
template = "{?commit_number}[{commit_number}] {/commit_number}({commit_type}) {message}"

# Without conditional blocks, using -n flag produces: "[] (feat) Add feature"
# With conditional blocks, using -n flag produces: "(feat) Add feature"
```

### Custom Commit Types

You can customize the available commit types:

```toml
# Add custom types to your config
commit_types = ["feat", "fix", "docs", "test", "chore", "refactor", "style", "perf"]
```

## Best Practices

1. **Commit Messages**
   - Use clear and descriptive messages
   - Follow conventional commit format
   - Reference issue numbers when applicable
   - Customize templates to match your project's style

2. **File Staging**
   - Use specific patterns for exclusion
   - Review staged files before committing
   - Keep exclusion patterns in version control
   - Use `--dry-run` to preview changes

3. **Branch Management**
   - Use feature branches for new features
   - Keep branches up to date with main
   - Delete branches after merging

4. **Workflow Integration**
   - Set up shell completion
   - Configure your preferred editor
   - Use interactive mode for quick commits
   - Leverage templates for consistent formatting

## Troubleshooting

### Common Issues

1. **Editor Not Opening**
   - Check if the editor is properly configured
   - Verify the editor is installed
   - Try using a different editor

2. **Pattern Exclusion Not Working**
   - Verify pattern syntax
   - Check for typos
   - Ensure patterns are properly quoted

3. **Commit Message Issues**
   - Check file permissions
   - Verify editor configuration
   - Try interactive mode

## Next Steps

- Explore the [Command Reference](Command-Reference) for detailed command information
- Set up [Shell Integration](Shell-Integration) for your preferred shell
- Check the [FAQ](FAQ) for common questions and answers 