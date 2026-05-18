# Configuration

Rona is configured through TOML files. All settings are optional — Rona works without any configuration file.

## File Locations

| Priority | Path | Scope |
|---|---|---|
| 1 (highest) | `./.rona.toml` | Current project |
| 2 | Extended file(s) declared via `extends` | Shared base config |
| 3 | `~/.config/rona.toml` | All projects for this user |
| 4 (lowest) | `~/.config/rona/config.toml` | Legacy global path (still supported) |

Project-level settings override global ones. You can also bypass this hierarchy entirely with the `--config <PATH>` flag, which loads only the specified file.

**TOML ordering constraint**: In TOML, every key-value pair that appears after a `[[extra_fields]]` header belongs to that array item, not the top-level table. Always declare `editor`, `commit_types`, `template`, and `field_order` **before** any `[[extra_fields]]` entry.

---

## Top-Level Options

### `extends`

```toml
extends = "path/to/base-config.toml"
```

Points to another TOML file whose settings are loaded as a base before the current file. Values in the current file override those in the extended file, so you only need to declare what differs.

The path is resolved relative to the file that declares `extends`. Absolute paths are also accepted. If the referenced file does not exist, Rona exits with an error.

A `.rona.toml` that contains only this key is valid and fully functional:

```toml
extends = "~/configs/rona-base.toml"
```

You can also extend and override selectively:

```toml
extends = "~/configs/rona-base.toml"
editor = "vim"   # overrides whatever editor is set in the base
```

---

### `editor`

```toml
editor = "nano"
```

The command used to open `commit_message.md` in non-interactive mode (`rona -g` without `-i`). Any editor launchable as `<editor> <file>` works.

Examples: `"vim"`, `"zed --wait"`, `"code --wait"`, `"emacs"`, `"nano"`

---

### `commit_types`

```toml
commit_types = ["feat", "fix", "docs", "refactor", "test", "chore"]
```

The list shown in the commit-type selector. When absent, Rona uses the built-in default: `["feat", "fix", "docs", "test", "chore"]`.

---

### `template`

```toml
template = "{?commit_number}[{commit_number}] {/commit_number}({commit_type} on {branch_name}) {message}"
```

Controls how the final commit message is formatted in interactive mode (`rona -g -i`).

**Built-in variables:**

| Variable | Value |
|---|---|
| `{commit_number}` | Incremental commit count on the current branch |
| `{commit_type}` | The type selected at the prompt |
| `{branch_name}` | Current branch name (type prefix such as `feat/` is stripped) |
| `{message}` | The message entered by the user |
| `{date}` | Today's date as `YYYY-MM-DD` |
| `{time}` | Current time as `HH:MM:SS` |
| `{author}` | Git author name (from `git config`) |
| `{email}` | Git author email (from `git config`) |

Any extra field defined under `[[extra_fields]]` is also available as `{name}`.

**Conditional blocks** — content is included only when the variable is non-empty:

```
{?variable}content{/variable}
```

This is mainly useful for `commit_number`, which is absent when using the `-n` flag:

```toml
# Renders "[42] feat: msg" normally, "feat: msg" with -n
template = "{?commit_number}[{commit_number}] {/commit_number}{commit_type}: {message}"
```

---

### `field_order`

```toml
field_order = ["scope", "message", "ticket"]
```

Controls the sequence of prompts shown in interactive mode after the commit-type selector. The reserved name `"message"` positions the built-in message prompt. Extra fields not listed are appended after all listed items.

Default (empty or absent): extra fields in declaration order, then `message`.

---

## Extra Fields

`[[extra_fields]]` entries add project-specific prompts to interactive mode. Each field becomes a template variable using its `name`.

```toml
[[extra_fields]]
name     = "scope"
prompt   = "Component scope"   # label shown to the user; defaults to name
kind     = "select"            # "text" (default) or "select"
required = false               # reject empty answers; default false
validation = "^[a-z]+"        # regex the entered value must match
```

### Prefetch

A `prefetch` block pre-populates the prompt from an external source.

```toml
[[extra_fields]]
name = "scope"
prefetch.source        = "command"                        # "command" or "branch"
prefetch.command       = "git log -20 --pretty=format:%s" # shell command (source = "command")
prefetch.extract_regex = "\\w+\\((?P<value>[^)]*)\\):"   # regex applied to each line / branch name
prefetch.deduplicate   = true                             # remove duplicates (command source only)
```

**`extract_regex` extraction priority:** named group `value` → capture group 1 → full match. A bare pattern like `[A-Z]+-[0-9]+` works and returns the whole match.

**Prompt behaviour by `kind` and prefetch result:**

| `kind` | Prefetch result | Behaviour |
|---|---|---|
| `select` | non-empty list | Select list + `(none)` (if optional) + `Other (enter manually)` |
| `select` | empty | Falls back to free-text |
| `text` | non-empty list from `command` | Same as select with non-empty list |
| `text` | 0–1 values from `branch` | Free-text with extracted value as default |
| `text` | nothing | Plain free-text |

When a field is skipped (optional + user chose `(none)`), the variable is absent. Use a conditional block to handle this: `{?scope}({scope}){/scope}`.

**Pressing Enter on a pre-filled default** always accepts it, regardless of the `validation` regex.

---

## Full Example

```toml
editor = "zed --wait"
commit_types = ["feat", "fix", "docs", "refactor", "test", "chore", "ci"]
template = "{?commit_number}[{commit_number}] {/commit_number}{commit_type}{?scope}({scope}){/scope}: {message}{?ticket} [{ticket}]{/ticket}"
field_order = ["scope", "message", "ticket"]

# --- scope ---
# Suggested from the last 20 commit subjects.
[[extra_fields]]
name = "scope"
prompt = "Select scope"
kind = "select"
required = false
prefetch.source = "command"
prefetch.command = "git log -20 --pretty=format:%s"
prefetch.extract_regex = "\\w+\\((?P<value>[^)]*)\\):"
prefetch.deduplicate = true

# --- ticket ---
# Default extracted from branch name, e.g. feat/PROJ-42_login -> PROJ-42.
[[extra_fields]]
name = "ticket"
prompt = "Ticket reference"
kind = "text"
required = false
validation = "^[A-Z]+-[0-9]+$"
prefetch.source = "branch"
prefetch.extract_regex = "[A-Z]+-[0-9]+"
```

For a fully annotated starting point, see `.rona.example.toml` in the repository root.

---

## See Also

- [Features](Features) — overview of what each option enables
- [Command Reference](Command-Reference) — `--config` flag and all commands
- [FAQ](FAQ) — common configuration questions
