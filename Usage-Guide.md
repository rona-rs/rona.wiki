# Usage Guide

## Basic Workflow

1. Stage files:
```bash
rona -a "*.rs" "*.log"      # Exclude patterns
```

2. Generate commit message:
```bash
rona -g                      # Opens editor
rona -g -i                   # Interactive mode
rona -g -n                   # Without commit number
```

3. Commit and push:
```bash
rona -c                      # Commit
rona -c -p                   # Commit and push
rona -c -y                   # Skip confirmation
rona -c -u                   # Unsigned commit
```

## Branch Sync

```bash
rona sync                    # Merge from main
rona sync -r                 # Rebase instead
rona sync -b develop         # From different branch
rona sync -n feature/new     # Create new branch
```

## Configuration

Create config:
```bash
rona config local            # .rona.toml
rona config global           # ~/.config/rona.toml
```

Check active config:
```bash
rona which-config
```

Custom template example (.rona.toml):
```toml
template = "[{commit_number}] ({commit_type}) {message}"
commit_types = ["feat", "fix", "docs", "test", "chore"]
```

## Common Examples

Feature:
```bash
rona -a "src/"
rona -g -i
rona -c -p
```

Bug fix:
```bash
rona -a "src/" -e "test_*.rs"
rona -g
rona -c -p
```

Quick commit:
```bash
rona -a "*" && rona -g -i && rona -c -y -p
```
