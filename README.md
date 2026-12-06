# Lusor plugins

Plugins that give AI agents your own iPhone or Android phone through [Lusor](https://lusor.ai).

| Plugin | What it does |
| --- | --- |
| [`lusor`](plugins/lusor) | Connects your agent to the Lusor MCP server at `https://mcp.lusor.ai/mcp`, so it can run tasks on your phones, read app data with scrape, map, crawl and interact, and control screens directly. |

The plugin follows the [Agent Plugins](https://agent-plugins.org) standard and carries the manifests Cursor, Factory Droid, Grok Build, Hermes Agent and Perplexity read. Install steps for each app are in the [plugin's README](plugins/lusor/README.md).

The Cursor and Hermes catalog listings are live; Grok Build is in review. Any app can also add Lusor by URL with the steps at [docs.lusor.ai/connect](https://docs.lusor.ai/connect).

## Factory Droid

```bash
droid plugin marketplace add lusor-ai/plugins
droid plugin install lusor@plugins
```

## Other apps

Any app that supports remote MCP servers can add `https://mcp.lusor.ai/mcp` directly. See [Connect an AI app](https://docs.lusor.ai/connect).

## License

[MIT](LICENSE)
