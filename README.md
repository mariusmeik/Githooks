# Global Git Hooks

A shared Git hooks directory that provides global hook functionality across all your repositories while preserving repository-specific hooks.

## How It Works

Each hook follows a simple passthrough pattern:

1. Run any global logic (like the JIRA commit message generator)
2. Check if the repository has its own hook in `.git/hooks/`
3. If it exists and is executable, run it with all original arguments
4. Exit with the repo hook's exit code (allowing it to abort operations)

This means:
- **Global hooks always run** across all repositories
- **Repo-specific hooks still work** - they're executed after the global hook
- **Repo hooks can abort** - if a repo hook fails, the git operation is aborted


## Features

- **First commit message generation** When you create your **first** commit on a branch with a JIRA-style name (e.g., `ABC-123-implement-new-feature`), the hook automatically generates a commit message:

```
ABC-123 implement new feature
```

This only happens on the **first commit** of a new branch, leaving subsequent commits untouched.

## Installation

### 1. Configure Git to use this hooks directory (can be placed anywhere)


```bash
git config --global core.hooksPath /path/to/.githooks
```

example
```bash
git config --global core.hooksPath C:\\repos\\.githooks
```

### 2. Ensure hooks are executable

```bash
chmod +x ~/.githooks/*
```

## Included Hooks

| Hook | Global Logic | Passthrough |
|------|--------------|-------------|
| `prepare-commit-msg` | JIRA branch → commit message | ✓ |
| `commit-msg` | - | ✓ |
| `pre-commit` | - | ✓ |
| `post-commit` | - | ✓ |
| `pre-push` | - | ✓ |
| `post-checkout` | - | ✓ |
| `post-merge` | - | ✓ |
| `pre-merge-commit` | - | ✓ |
| `pre-rebase` | - | ✓ |
| `post-rewrite` | - | ✓ |

## Adding Custom Global Logic

To add global functionality to any hook, edit the hook file and add your logic **before** the passthrough section:

```bash
#!/bin/bash

# ---- Your custom global logic here ----
echo "Running global pre-commit checks..."

# ---- Passthrough to repo-specific hook ----
REPO_HOOKS_DIR="$(git rev-parse --git-dir)/hooks"
HOOK_NAME="pre-commit"

for hook in "$REPO_HOOKS_DIR/$HOOK_NAME"; do
    [ -f "$hook" ] || continue
    [ -x "$hook" ] || continue
    "$hook" "$@" || exit 1
done
```

## Disabling Global Hooks

### Temporarily (single command)

```bash
git -c core.hooksPath= commit -m "message"
```

### For a specific repository

```bash
cd /path/to/repo
git config core.hooksPath .git/hooks
```

### Globally

```bash
git config --global --unset core.hooksPath
```
