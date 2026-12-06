# Lusor plugins

Plugins that give AI agents your own iPhone or Android phone through [Lusor](https://lusor.ai).

| Plugin | What it does |
| --- | --- |
| [`lusor`](plugins/lusor) | Connects your agent to the Lusor MCP server at `https://mcp.lusor.ai/mcp` with 17 `lusor_*` OAuth tools (24 with an API key), Claude slash commands (`/setup`, `/agent`, `/scrape`, `/map`, `/crawl`, `/interact`), and workflow skills. |

The plugin follows the [Agent Plugins](https://agent-plugins.org) standard and carries manifests for Claude (web, Desktop, Cowork, and Claude Code), Cursor, Factory Droid, Grok Build, Hermes Agent, and Perplexity. Install steps for each app are in the [plugin's README](plugins/lusor/README.md).

## Claude Code

```text
/plugin marketplace add lusor-ai/plugins
/plugin install lusor@lusor
```

Then run `/lusor:setup` (or `/mcp`, select **lusor**, and choose **Authenticate**).

## Factory Droid

```bash
droid plugin marketplace add lusor-ai/plugins
droid plugin install lusor@plugins
```

## Other apps

Any app that supports remote MCP servers can add `https://mcp.lusor.ai/mcp` directly. See [Connect an AI app](https://docs.lusor.ai/connect).

## License

[MIT](LICENSE)
