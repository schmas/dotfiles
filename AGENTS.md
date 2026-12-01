# AGENTS.md

This file provides guidance to coding agents (Claude Code, Codex and others) when working with code in this repository.

## Repository Overview

Personal dotfiles managed by **chezmoi** for cross-platform shell configuration (Fish, Zsh, Bash) on macOS and Linux. All secrets are stored in 1Password and injected via templates.

## Essential Commands

```bash
# Preview changes before applying
chezmoi apply --dry-run --verbose

# Apply configuration changes
chezmoi apply

# Check what changed since last apply
chezmoi status

# Pull and apply latest from remote
chezmoi update

# Update all tools (brew, mise, rust, chezmoi, fisher)
upall

# Debug template output
chezmoi execute-template < path/to/file.tmpl
```

## Architecture Quick Reference

**Chezmoi file prefixes:**

- `dot_` → dotfile (becomes `.filename`)
- `private_` → sensitive directory
- `executable_` → script with 755 permissions
- `.tmpl` suffix → Go template processed at apply time

**Shell config load order** (numeric prefix in each
`home/dot_config/private_{fish,zsh,bash}/conf.d/`):

```
00-*   Plugin-manager and Homebrew shellenv bootstrap
05-*   Source the shared ~/.config/env/*.env + ~/.config/path/*.path files
10-*   Common env, abbreviations, colors
20-*   OS-specific env (darwin/linux)
49-50  Readline input, completions
70-*   Tool init (Starship, Zellij, Worktrunk, Yazi)
98-*   Sheldon (Zsh/Bash)
99-*   Aliases (Zsh/Bash, templated)
zzz-*  Late load — Mise, FZF, Atuin, Television
```

Nothing may depend on a module with an equal or higher prefix; a new module takes
the lowest prefix its dependencies allow. Owning table:
[System Architecture](./.agents/docs/system-architecture.md#shell-configuration-numeric-load-order).

**Machine data:** `chezmoi init` asks no questions. `home/.chezmoi.yaml.tmpl` derives `os_id`, `os_id_like` and `is_wsl`; `using_nix` is always `false`. There are no profiles.

## Packs (private chezmoi instances)

Private files live in **packs**: separate private repos, each a full chezmoi
source run as its own instance (source `~/.local/share/chezmoi-<name>`, config
`~/.config/chezmoi-<name>/chezmoi.toml`). This repo never names a pack and never
depends on one.

- `czm` = chezmoi on this repo. `czm-<short>` = chezmoi on one pack (owned by
  the pack). `czp` = all instances: `install <url>`, `list`, `check`, `update`,
  `apply`, `diff`, `status`.
- Never add a file here that a pack manages, and never make a pack manage a
  file this repo manages. Run `czp check` after such a change.
- Drop-in points for packs: `~/.ssh/config.d/*`, `~/.config/env/*.env`,
  `~/.config/path/*.path`, `~/.config/upall/steps.d/*.toml`,
  `~/.config/worktrunk/post-start.d/*`, shell `conf.d`/`functions`/`completions`,
  `~/bin`. Owning table:
  [System Architecture](./.agents/docs/system-architecture.md#packs-private-chezmoi-instances).
- Tests (`czm`, `czp`, the SSH Include move, the worktrunk drop-ins):
  `for t in tests/*.test.sh; do bash "$t" || break; done`
  (`tests/` is outside the source root, so it is never applied).

## Key Directories

```
home/
├── dot_config/                  # App configs
│   ├── etc/Brewfile.tmpl        # All packages (brews + casks)
│   ├── private_fish/conf.d/     # Fish shell modules
│   ├── private_zsh/conf.d/      # Zsh shell modules
│   └── private_bash/conf.d/     # Bash shell modules
├── bin/                         # Utility scripts
└── .chezmoiscripts/
    ├── 00-run-before/           # Pre-apply: 1Password, Homebrew, packages
    └── 01-common/               # Post-apply: macOS defaults, Linux setup, tools
```

## Package Management

Packages are managed via `~/.config/etc/Brewfile` (Homebrew):

```bash
# Add a package
echo 'brew "package-name"' >> home/dot_config/etc/Brewfile.tmpl

# Add a macOS app
echo 'cask "app-name"' >> home/dot_config/etc/Brewfile.tmpl

# Apply changes
chezmoi apply
```

Scripts automatically install packages during `chezmoi apply`:

- **macOS:** `.chezmoiscripts/00-run-before/run_onchange_before_02-install-packages-from-brewfile.sh.tmpl`
- **Linux:** `.chezmoiscripts/01-common/run_onchange_after_00-linux-system-setup.sh.tmpl`

## Template Patterns

```go
// OS detection
{{ if eq .chezmoi.os "darwin" }}macOS{{ else }}Linux{{ end }}

// WSL conditionals
{{ if .is_wsl }}WSL only{{ end }}

// 1Password secret injection
{{ onepasswordRead "op://Dotfiles/github/email" }}
```

## Utility Scripts (bin/)

| Script                              | Purpose                                                                                           |
| ----------------------------------- | ------------------------------------------------------------------------------------------------- |
| `upall`                             | Master update TUI (Go binary, auto-fetched to `~/.local/bin`); `upall-classic` = v2 bash fallback |
| `osupdate`                          | OS-specific updates (apt/dnf/pacman/mas)                                                          |
| `gpg-backup` / `gpg-restore-backup` | GPG key backup to 1Password                                                                       |
| `setup-atuin`                       | Configure history system                                                                          |
| `brewup`                            | Homebrew update shortcut                                                                          |
| `vidproc`                           | Shrink videos (files or folders) for review and AI chat uploads: resize, speed up, compress       |
| `peek` / `skill-cat` / `git-brief`  | Compact reads for agents: file ranges and grep, SKILL.md plus references, git summary and capped diffs |

## Plugin Systems

- **Fish:** Fisher plugins in `fish_plugins`, auto-installed via `00-install_fisher.fish`
- **Zsh/Bash:** Sheldon plugins in `dot_config/private_{zsh,bash}/etc/sheldon/plugins.toml`
  (one list per shell), init in `98-sheldon.*`

## Cross-Shell Consistency

Aliases must be identical across Zsh and Bash (shared template logic). Fish uses abbreviations in `10-abbr.fish`. Update `SHELL-REFERENCE.md` when modifying aliases.

## Commit Convention

Use conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `style:`, `perf:`

Examples:

```
feat(fish): add docker compose abbreviations
fix(git): correct signing key path in template
docs: update SHELL-REFERENCE with new aliases
```

## Documentation

| Doc                                                               | Content                                       |
| ----------------------------------------------------------------- | --------------------------------------------- |
| [project-overview-pdr.md](./.agents/docs/project-overview-pdr.md) | Intent, goals, non-goals, principles          |
| [system-architecture.md](./.agents/docs/system-architecture.md)   | Boundaries, load order, decision ledger       |
| [code-standards.md](./.agents/docs/code-standards.md)             | Naming, templates, aliases, security          |
| [deployment-guide.md](./.agents/docs/deployment-guide.md)         | Installation, apply pipeline, troubleshooting |
| [project-roadmap.md](./.agents/docs/project-roadmap.md)           | Stateful record: open questions               |
| [codebase-summary.md](./.agents/docs/codebase-summary.md)         | Navigation map: concern → location            |
| [claude-code-setup.md](./docs/claude-code-setup.md)               | Claude CLI, marketplaces, plugins, MCP servers |
| [SHELL-REFERENCE.md](./SHELL-REFERENCE.md)                        | All aliases/functions                         |
| [SHORTCUTS-REFERENCE.md](./SHORTCUTS-REFERENCE.md)                | Terminal keyboard shortcuts                   |

## Claude Code setup

When you add or remove a Claude Code plugin, marketplace or MCP server, update
[docs/claude-code-setup.md](./docs/claude-code-setup.md) in the same change.
