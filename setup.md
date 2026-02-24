## Table of Contents

- [One-Time Shell Setup](#one-time-shell-setup)

---

## One-Time Shell Setup

The CLI requires auth flags on **every** call. The easiest way to avoid typing them repeatedly is to set shell environment variables once and add a thin wrapper function.

Open the right file for your OS:

```bash
# macOS (zsh is the default shell since macOS Catalina)
nano ~/.zshrc

# Linux (bash is the default on most distros)
nano ~/.bashrc
```

Once nano opens, scroll to the bottom, paste the block below, then save and exit:
- **Save:** `Ctrl+O` → press `Enter` to confirm
- **Exit:** `Ctrl+X`

```bash
# ── Divyam CLI setup ──────────────────────────────────────────────────────────

# Auth + endpoint (required on every call)
# Option A — Service account token (recommended for automation)
export DIVYAM_TOKEN="your-service-account-token"
export DIVYAM_ENDPOINT="https://api.divyam.ai"   # omit to use the default

# Option B — Email + password (for admin/interactive use)
export DIVYAM_USER="you@yourcompany.com"
export DIVYAM_PASSWORD="your-password"

# Per-project context (update as you switch orgs / service accounts)
export DIVYAM_ORG="42"
export DIVYAM_SA="sa-abc-123"

# Wrapper — Option A: token auth (recommended)
divyam() {
  command divyam \
    -e "${DIVYAM_ENDPOINT:-https://api.divyam.ai}" \
    -t "$DIVYAM_TOKEN" \
    "$@"
}

# Wrapper — Option B: email + password auth (use instead of the above if preferred)
# divyam() {
#   command divyam \
#     -e "${DIVYAM_ENDPOINT:-https://api.divyam.ai}" \
#     -u "$DIVYAM_USER" \
#     -p "$DIVYAM_PASSWORD" \
#     "$@"
# }
```

Then reload your shell:
```bash
source ~/.zshrc   # or source ~/.bashrc
```

**With this in place, every command in this guide is short:**
```bash
divyam org ls                        # no -e or -t needed
divyam sa create -o $DIVYAM_ORG --name "prod-sa"
```

> **Without the wrapper** (e.g. in CI or on a new machine), add `-t $TOKEN` (or `-u email -p`) to every command. All "explicit form" examples are shown in the [Global Options](#4-global-options) section.
