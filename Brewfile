# =============================================================================
# Brewfile — Homebrew bundle for macOS
# Usage: brew bundle --file=Brewfile  (or `make brew-bundle`)
# =============================================================================

# ── Taps ─────────────────────────────────────────────────────────────────────
# homebrew/cask-fonts was deprecated and emptied — every font below now lives in
# homebrew/cask, so tapping it just fails the whole bundle. Don't add it back.
tap "jesseduffield/lazygit"

# ── Core CLI Tools ────────────────────────────────────────────────────────────
brew "git"
brew "curl"
brew "wget"
brew "zsh"
brew "tmux"
brew "neovim"
brew "jq"
brew "yq"           # YAML processor (like jq for YAML)
brew "rsync"
brew "tree"
brew "htop"
brew "watch"
brew "gnupg"        # GPG for commit signing
brew "openssh"
brew "duti"         # Set default apps per file type (used by scripts/macos.sh)

# ── Modern CLI Replacements ───────────────────────────────────────────────────
brew "eza"          # ls
brew "bat"          # cat
brew "glow"         # markdown viewer (renders .md in the terminal)
brew "ripgrep"      # grep
brew "fd"           # find
brew "fzf"          # fuzzy finder
brew "zoxide"       # smart cd
brew "delta"        # git diffs
brew "bottom"       # htop alternative (btm)
brew "dust"         # du alternative
brew "procs"        # ps alternative

# ── Developer Tools ───────────────────────────────────────────────────────────
brew "gh"           # GitHub CLI
brew "lazygit"      # Git TUI
brew "direnv"       # Per-directory .env files
brew "act"          # Run GitHub Actions locally
brew "httpie"       # HTTP client (http/https commands)
brew "tldr"         # Simplified man pages

# ── Languages & Runtimes ──────────────────────────────────────────────────────
brew "rustup"       # Rust toolchain manager
brew "go"           # Go
# Node.js is managed by nvm (see shell/exports.zsh), not Homebrew. Don't add
# brew "node" back — it shadows nvm for anything that doesn't source zshrc.
brew "python@3.12"  # Python
# .NET pinned to the 8.x LTS SDK; shell/exports.zsh puts this keg first in PATH.
brew "dotnet@8"     # .NET SDK 8 (LTS)

# ── DevOps & Cloud ────────────────────────────────────────────────────────────
brew "docker-completion"
brew "kubectl"
brew "helm"
brew "awscli"

# ── Fonts ─────────────────────────────────────────────────────────────────────
cask "font-cascadia-code-nf"    # Primary coding font (Nerd Font)
cask "font-fira-code-nerd-font" # Fallback

# ── GUI Applications ─────────────────────────────────────────────────────────
cask "visual-studio-code"
cask "warp"             # Modern terminal
cask "raycast"          # Spotlight replacement
cask "iterm2"           # Terminal emulator
# Renamed upstream from "docker". Its installer needs an admin password for
# /usr/local/bin, so this one cask can't be installed unattended.
cask "docker-desktop"   # Docker Desktop
cask "arc"              # Browser
cask "tableplus"        # Database GUI
cask "postman"          # API client
cask "obsidian"         # Note-taking
cask "rectangle"        # Window management (free)
cask "karabiner-elements" # Key remapping (Cmd+←/→ word jumps)
cask "jordanbaird-ice"  # Menu bar manager (hide/show menu bar icons)
