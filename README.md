# Lusor plugins

[Lusor](https://lusor.ai) is mobile automation and app data infrastructure for AI agents. This repository is maintained and published from the same source in [lusor-ai/lusor](https://github.com/lusor-ai/lusor) so existing marketplace installs stay live.

- Website: [lusor.ai](https://lusor.ai)
- Main open-source repository: [github.com/lusor-ai/lusor](https://github.com/lusor-ai/lusor)
- Setup guide: [docs.lusor.ai/connect](https://docs.lusor.ai/connect)

| Plugin | What it does |
| --- | --- |
| [`lusor`](plugins/lusor) | Connects your agent to the Lusor MCP server at `https://mcp.lusor.ai/mcp` with 19 `lusor_*` OAuth tools (26 with an API key), Claude slash commands (`/setup`, `/agent`, `/scrape`, `/map`, `/crawl`, `/interact`), and workflow skills. |

The plugin follows the [Agent Plugins](https://agent-plugins.org) standard and includes manifests for Claude (web, Desktop, Cowork, and Claude Code), Cursor, Factory Droid, Grok Build, Hermes Agent, and Perplexity. Full tool details and setup notes are in the [plugin README](plugins/lusor/README.md).

## Claude Code

```text
/plugin marketplace add lusor-ai/lusor
/plugin install lusor@lusor
```

Existing installs added from `lusor-ai/plugins` continue to work because this repository mirrors every plugin release.

Then run `/lusor:setup` (or `/mcp`, select `lusor`, and choose Authenticate).

## Factory Droid

```bash
droid plugin marketplace add lusor-ai/lusor
droid plugin install lusor@lusor
```

## Hermes Agent

```bash
hermes plugins install lusor
hermes mcp add lusor --url https://mcp.lusor.ai/mcp --auth oauth
```

Add `trust: untrusted` to the `lusor` entry in `config.yaml` so Hermes asks before each tool that changes something.

## Other apps

Any app that supports remote MCP servers can add `https://mcp.lusor.ai/mcp` directly. See [Connect an AI app](https://docs.lusor.ai/connect).

## Contributing

Open issues and pull requests in [github.com/lusor-ai/lusor](https://github.com/lusor-ai/lusor). This repository is maintained and published from the same source in `lusor-ai/lusor` on each plugin release.

## License

[MIT](LICENSE)
