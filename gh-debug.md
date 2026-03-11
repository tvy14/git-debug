# Git Authentication Debug Log (WSL + GitHub CLI)

**Date:** 2026-03-11
**Environment:** WSL2 (Linux on Windows), GitHub CLI (`gh`)

---

## Problem

`git pull` / `git fetch` kept prompting for username and password despite being logged in via `gh auth status`.

---

## Diagnosis

### 1. Verified `gh` login was working

```bash
gh auth status
```

Output confirmed:
- Logged in to `github.com` as `tvy14`
- Protocol: `https`
- Token scopes: `repo`, `workflow`, `gist`, `read:org`

### 2. Checked git credential configuration

```bash
git config --list --show-origin | grep -E "credential|url|remote"
```

Key finding:

```
file:/home/stellar/.gitconfig    credential.helper=
```

The `credential.helper` was explicitly set to an **empty string** in `~/.gitconfig`. This overrides any credential helper set by `gh auth setup-git`, effectively disabling all credential helpers and causing git to fall back to manual username/password prompts.

---

## Root Cause

An empty `credential.helper=` entry in `~/.gitconfig` explicitly disables credential helpers globally — it does not "use the default", it actively clears all helpers. This means `gh`'s credential store is bypassed entirely.

---

## Fix

### Step 1: Attempted `gh auth setup-git`

```bash
gh auth setup-git
```

This ran without errors but had no visible effect because the empty `credential.helper=` still took precedence.

### Step 2: Remove the empty entry and set `gh` as the credential helper

```bash
git config --global --unset credential.helper
git config --global credential.helper "$(which gh) auth git-credential"
```

### Step 3: Verified the fix

```bash
git config --list | grep credential
# Output: credential.helper=/snap/bin/gh auth git-credential
```

---

## Result

Git now uses `gh auth git-credential` as the credential helper. `git pull` / `git fetch` no longer prompts for username and password.

---

## Notes

- `gh` is installed via Snap on this system, so the path is `/snap/bin/gh` (not `/usr/bin/gh`).
- If the issue recurs after a system update or snap refresh, re-run the fix step.
- If using Windows git credential manager alongside WSL, conflicts can occur — prefer keeping credential handling inside WSL using `gh`.
