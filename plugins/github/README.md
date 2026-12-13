# github

GitHub's official remote MCP server (`https://api.githubcopilot.com/mcp/`) for Claude Code. Manage repositories, issues, pull requests, code search, Actions, and more without leaving the terminal.

Part of the [Li-Wind Claude Code Marketplace](../../README.md).

## Install

```text
/plugin marketplace add https://github.com/Li-Wind/claude-marketplace.git
/plugin install github@li-wind-marketplace
```

## Authentication

The plugin needs a GitHub personal access token, created at <https://github.com/settings/tokens>:

- **Classic token:** grant `repo` and `read:org` (add `read:user` for profile data).
- **Fine-grained token:** grant only the repositories and permissions you need — for example Contents, Issues, and Pull requests (read/write).

The install flow prompts for the token and Claude Code stores it securely. Change it later with:

```text
/plugin configure github@li-wind-marketplace
```

## Verify

Run `/mcp` inside Claude Code and check that `github` is connected, or ask Claude to fetch your profile — a successful `get_me` confirms the token works.

See the [GitHub MCP server documentation](https://github.com/github/github-mcp-server) for the full tool set and security notes.
