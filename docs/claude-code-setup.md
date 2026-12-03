# Claude Code setup

Install the Claude CLI by hand, then give this file to Claude and ask it to set up the rest.
Chezmoi manages `~/.claude` (settings, rules, hooks). It does not install the CLI, marketplaces or plugins.

## 1. Install the CLI

```bash
curl -fsSL https://claude.ai/install.sh | bash
claude --version
```

## 2. Clone the directory marketplace

The `schmas` marketplace is a local directory, not a remote source. Clone it first, to the path below.

```bash
git clone git@github.com:schmas/claude-plugins.git ~/projects/claude/claude-plugins
```

## 3. Add the marketplaces

`claude-plugins-official` is built in. The settings file `~/.claude/settings.json` already lists the others in `extraKnownMarketplaces`.
If a marketplace is missing, add it with `claude plugin marketplace add <source>`.

| Marketplace | Source |
| --- | --- |
| `schmas` | directory `~/projects/claude/claude-plugins` |
| `typesafe-ai` | github `typesafe-ai/skills` |
| `unifi-plugins` | github `sirkirby/unifi-mcp` |
| `worktrunk` | github `max-sixty/worktrunk` |
| `cloudflare` | github `cloudflare/skills` |
| `diagram-design` | github `cathrynlavery/diagram-design` |
| `agricidaniel-claude-obsidian` | github `AgriciDaniel/claude-obsidian` |
| `claude-plugins-official` | github `anthropics/claude-plugins-official` (built in) |

## 4. Install the plugins

Install each plugin with `claude plugin install <plugin>@<marketplace>`.
The state column is the value in `enabledPlugins`. Install a disabled plugin only if you need it, then keep it disabled.

| Plugin | Marketplace | State |
| --- | --- | --- |
| `chrome-devtools-mcp` | `claude-plugins-official` | enabled |
| `claude-obsidian` | `agricidaniel-claude-obsidian` | enabled |
| `clean-view` | `schmas` | enabled |
| `cloudflare` | `cloudflare` | disabled |
| `context7` | `claude-plugins-official` | enabled |
| `cowork-plugin-management` | `claude-plugins-official` | disabled |
| `diagram-design` | `diagram-design` | enabled |
| `jdtls-lsp` | `claude-plugins-official` | enabled |
| `mattpocock-skills` | `claude-plugins-official` | enabled |
| `plugin-dev` | `claude-plugins-official` | disabled |
| `pyright-lsp` | `claude-plugins-official` | enabled |
| `rust-analyzer-lsp` | `claude-plugins-official` | disabled |
| `skillbox` | `schmas` | enabled |
| `superpowers` | `claude-plugins-official` | enabled |
| `swift-lsp` | `claude-plugins-official` | disabled |
| `toolbox` | `schmas` | enabled |
| `typesafe` | `typesafe-ai` | disabled |
| `unifi-network` | `unifi-plugins` | disabled |
| `worktrunk` | `worktrunk` | enabled |

`claude-obsidian` needs Python 3.11 or newer. Install it at user scope:

```bash
claude plugin marketplace add AgriciDaniel/claude-obsidian
claude plugin install claude-obsidian@agricidaniel-claude-obsidian
```

Its vault is `My Drive/98_Obsidian/Wiki` on Google Drive. A new computer gets it through Drive sync.

Private plugins come from the private overlays. See the private dotfiles repos for them.

## 5. MCP servers

The setup registers no MCP server by hand. These servers are in use and come from plugins or connectors:

| Server | Source |
| --- | --- |
| `plugin:chrome-devtools-mcp:chrome-devtools` | plugin `chrome-devtools-mcp` |
| `plugin:context7:context7` | plugin `context7` |
| `claude.ai Slack` | claude.ai connector (enable it in the claude.ai account) |

Check the list with `claude mcp list`. Do not add `chrome-devtools` by hand, because the plugin already provides it.

## Keep this file current

When you add or remove a plugin, a marketplace or an MCP server, update this file in the same change.
Regenerate the lists from the settings file:

```bash
jq -r '.enabledPlugins | to_entries[] | "\(.key) \(.value)"' ~/.claude/settings.json
jq -r '.extraKnownMarketplaces | keys[]' ~/.claude/settings.json
claude mcp list
```
