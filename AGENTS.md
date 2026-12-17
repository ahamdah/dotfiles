# AGENTS.md — Dotfiles Development Environment

This repository manages personal development environment configuration across **macOS**, **Ubuntu/Linux**, and **WSL2**.

## Repository Structure

```
dotfiles/
├── shell/
│   ├── .zshenv             ← Minimal env for every zsh (non-interactive too)
│   ├── .zshrc              ← Sources all modules below
│   ├── exports.zsh         ← PATH, env vars, tool exports
│   ├── plugins.zsh         ← OMZ plugin list + theme (ZSH_THEME="gruvbox")
│   ├── aliases.zsh         ← Aliases (cross-platform guarded)
│   ├── functions.zsh       ← Shell functions (mkcd, extract, fcd, ...)
│   ├── keybindings.zsh     ← bindkey + ZLE widgets
│   ├── gruvbox.zsh-theme   ← Custom Gruvbox Dark OMZ prompt
│   ├── .tmux.conf          ← Tmux (Gruvbox Dark theme, TPM)
│   ├── tmux-stats.sh       ← CPU/RAM/disk/Claude state for the tmux status bar
│   └── claude-tmux-hook.sh ← Claude Code hook: busy/free state per tmux pane
├── config/
│   ├── git/                ← .gitconfig, .gitconfig-work, .gitignore_global, gh credential helper
│   ├── iterm2/
│   │   ├── DynamicProfiles/gruvbox.json            ← Gruvbox Dark profile (auto-loaded)
│   │   └── preferences/com.googlecode.iterm2.plist ← Full iTerm2 settings
│   ├── karabiner/karabiner.json ← Cmd+←/→ → word jumps system-wide (dir symlinked)
│   ├── lazygit/config.yml  ← Gruvbox Dark theme
│   ├── nvim/               ← Neovim (lazy.nvim, one file per plugin in lua/plugins/)
│   └── vscode/             ← settings.json, keybindings.json, install-extensions.sh
├── scripts/
│   ├── setup.sh            ← Full installer (macOS + Linux)
│   ├── link.sh             ← Symlinks only
│   ├── update.sh           ← Update all tools
│   ├── macos.sh            ← macOS system defaults
│   └── wsl-port-forward.ps1 ← Windows: forward ports to WSL2
├── .github/workflows/check.yml ← CI: syntax + config validation
├── Brewfile                ← Full macOS app manifest (make brew-bundle)
├── Makefile                ← Entry point
├── Dockerfile              ← Ubuntu 22.04 test container
└── README.md
```

## Commands

```bash
make install      # Install tools + link dotfiles
make link         # Create symlinks only
make link-force   # Overwrite existing symlinks
make update       # git pull + re-link
make check        # Validate all shell scripts + JSON
make macos        # Apply macOS system defaults
make brew-bundle  # Install everything in the Brewfile
make clean        # Remove all symlinks
```

### Docker test

```bash
docker build -t dotfiles-dev .
docker run --rm dotfiles-dev
```

### Manual validation

```bash
bash -n scripts/setup.sh
bash -n scripts/link.sh
bash -n shell/.zshrc
shellcheck scripts/setup.sh   # if shellcheck installed
```

---

## Code Style

### Shell Scripts

- `set -euo pipefail` at the top of every script
- 2-space indentation
- `snake_case` for variables, `UPPER_CASE` for env vars
- `[[ ]]` not `[ ]` for conditions
- Quote all variable expansions: `"$var"`
- `$(...)` not backticks for substitution

### Zsh Module Order (`.zshrc`)

1. `exports.zsh` — PATH and env vars first
2. `plugins.zsh` — OMZ config + source
3. `aliases.zsh` — depends on tools being in PATH
4. `keybindings.zsh` — ZLE widgets last

### Cross-platform Guards

```zsh
# macOS-only
if [[ "$(uname)" == "Darwin" ]]; then
  ...
fi

# WSL-only
if grep -qi microsoft /proc/version 2>/dev/null; then
  ...
fi
```

---

## Editor Setup

- **Font**: Cascadia Code NF (Nerd Font), 16px, ligatures on
- **Theme**: Visual Studio Dark (VS Code); Gruvbox Dark everywhere else (terminal, tmux, nvim, lazygit)
- **Icons**: Catppuccin Mocha icon theme
- **Format on save**: enabled

## Key Tool Notes

| Tool | Note |
|------|------|
| `zoxide` | Replaces `cd` — init'd with `--cmd cd` in `.zshrc` |
| `eza` | Replaces `ls` — only aliased if binary exists (safe) |
| `bat` | Replaces `cat` — only aliased if binary exists |
| `delta` | Git pager — configured in `config/git/.gitconfig` |
| `nvm` | Sourced in `exports.zsh`, not `.zshrc` directly |
| `tmux` | Prefix is `Ctrl+Space` (or `Ctrl+b`); plugins auto-restore sessions |
| `iTerm2` | Gruvbox Dark dynamic profile, symlinked by `link.sh`; `scripts/macos.sh` sets it as default |
| `Karabiner` | Cmd+←/→ → Option+←/→ (word jumps, Shift selects) , Cmd+↑/↓ → paragraph jumps (not in terminals/VS Code), and Cmd+Delete / Cmd+Fn+Delete → delete word (Ctrl+W / Esc d in terminals) in every app; iTerm2 profile also maps Cmd/Option+←/→ to ESC b/f so the terminal works without it |
