# Li-Wind's Claude Code Marketplace

A personal [Claude Code](https://claude.com/claude-code) plugin marketplace.

## Quick start

```text
/plugin marketplace add https://github.com/Li-Wind/claude-marketplace
/plugin install github@li-wind-marketplace
```

Update later with `/plugin marketplace update li-wind-marketplace`.

## Plugins

### `github`

GitHub's official remote MCP server (`https://api.githubcopilot.com/mcp/`). Manage repositories, issues, pull requests, code search, Actions, and more from Claude Code.

The plugin needs a GitHub personal access token, created at <https://github.com/settings/tokens>:

- **Classic token:** grant `repo` and `read:org` (add `read:user` for profile data).
- **Fine-grained token:** grant only the repositories and permissions you need — for example Contents, Issues, and Pull requests (read/write).

The install flow prompts for the token; Claude Code stores it securely. Change it later with `/plugin configure github@li-wind-marketplace`.

Verify with `/mcp` inside Claude Code. See the [GitHub MCP server documentation](https://github.com/github/github-mcp-server) for the full tool set and security notes.
