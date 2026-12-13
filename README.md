# Li-Wind's Claude Code Marketplace

[![Claude Code](https://img.shields.io/badge/Claude_Code-plugin_marketplace-D97757)](https://claude.com/claude-code)
[![GitHub MCP](https://img.shields.io/badge/MCP-GitHub-181717?logo=github&logoColor=white)](https://github.com/github/github-mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Li-Wind/claude-marketplace?style=social)](https://github.com/Li-Wind/claude-marketplace)

A personal [Claude Code](https://claude.com/claude-code) plugin marketplace.

## Quick start

```text
/plugin marketplace add https://github.com/Li-Wind/claude-marketplace.git
/plugin install github@li-wind-marketplace
```

Update later with `/plugin marketplace update li-wind-marketplace`.

## Plugins

- **[github](plugins/github/README.md)** — GitHub's official remote MCP server (`https://api.githubcopilot.com/mcp/`). Manage repositories, issues, pull requests, code search, Actions, and more from Claude Code. See the [plugin README](plugins/github/README.md) for token setup and verification.
