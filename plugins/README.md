# Claude Code Plugins

Anthropic's plugins are developed in [claude-plugins-official](https://github.com/anthropics/claude-plugins-official). The `claude-code-plugins` marketplace in this repository still lists them, and installs them from there. The `claude-opus-4-5-migration` plugin has been retired.

## What are Claude Code Plugins?

Claude Code plugins are extensions that enhance Claude Code with custom slash commands, specialized agents, hooks, and MCP servers. Plugins can be shared across projects and teams, providing consistent tooling and workflows.

Learn more in the [official plugins documentation](https://code.claude.com/docs/en/plugins/overview).

## Installation

To use plugins in your own projects, install Claude Code with one of the recommended methods. The npm package `@anthropic-ai/claude-code` is deprecated; see the [setup documentation](https://code.claude.com/docs/en/setup) for all install options, uninstall steps, and troubleshooting.

MacOS/Linux:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://claude.ai/install.ps1 | iex
```

Then navigate to your project and run Claude Code:

```bash
claude
```

Use the `/plugin` command to install plugins from marketplaces, or configure them in your project's `.claude/settings.json`.

For detailed plugin installation and configuration, see the [official plugins documentation](https://code.claude.com/docs/en/plugins/overview).

## Plugin Structure

Each plugin follows the standard Claude Code plugin structure:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── commands/                # Slash commands (optional)
├── agents/                  # Specialized agents (optional)
├── skills/                  # Agent Skills (optional)
├── hooks/                   # Event handlers (optional)
├── .mcp.json                # External tool configuration (optional)
└── README.md                # Plugin documentation
```

## Contributing

New plugins belong in [claude-plugins-official](https://github.com/anthropics/claude-plugins-official).

## Learn More

- [Claude Code Documentation](https://code.claude.com/docs/en/overview)
- [Plugin System Documentation](https://code.claude.com/docs/en/plugins/overview)
- [Agent SDK Documentation](https://code.claude.com/docs/en/agent-sdk/overview)
