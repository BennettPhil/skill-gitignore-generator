---
name: gitignore-generator
description: A tool that generates language-specific and tool-specific .gitignore files with annotated sections.
version: 0.1.0
license: Apache-2.0
---

# Gitignore Generator

## Purpose
This skill generates comprehensive `.gitignore` files tailored to specific languages, frameworks, or tools (e.g., Node.js, Python, macOS, VSCode). It provides annotated patterns to help you keep your repository clean and avoid committing unnecessary files.

## Quick Start

```bash
$ ./scripts/run.sh node,macos,vscode
# .gitignore for node, macos, vscode
...
```

## Usage Examples

### Example: Generate for Python and PyCharm

```bash
$ ./scripts/run.sh python,pycharm
# .gitignore for python, pycharm
...
```

### Example: Generate for Go

```bash
$ ./scripts/run.sh go
# .gitignore for go
...
```

## Smoke Tests

```bash
#!/usr/bin/env bash
set -euo pipefail
PASS=0; FAIL=0
check() {
  local desc="$1" needle="$2" actual="$3"
  if echo "$actual" | grep -q "$needle"; then
    ((PASS++)); echo "PASS: $desc"
  else
    ((FAIL++)); echo "FAIL: $desc (expected to contain '$needle')"
  fi
}

# Node check
check "node check" "node_modules" "$(/scripts/run.sh node)"

# MacOS check
check "macos check" ".DS_Store" "$(/scripts/run.sh macos)"

echo "$PASS passed, $FAIL failed"
[ "$FAIL" -eq 0 ]
```

## Options Reference

| Flag | Default | Description |
|------|---------|-------------|
| `--list` | - | List all supported languages/tools |
| `--help` | - | Show usage information |

## Error Handling

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Usage error (invalid target) |
| 2 | Runtime error |
