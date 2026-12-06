---
description: Connect your Lusor account, verify your phones, and check that the Lusor MCP tools respond
disable-model-invocation: true
---

# Lusor setup

This plugin connects to Lusor's hosted MCP server (`https://mcp.lusor.ai/mcp`). It needs no local CLI and no API key pasted in chat.

1. Check whether the `lusor_*` MCP tools are available in this session. If they are, call `lusor_list_phones` (read-only, free) to verify the connection.
2. If the tools are missing or the call reports an authentication error, tell the user to open the plugin's **Connectors** tab in Claude (or run `/mcp` in Claude Code, select **lusor**, and choose **Authenticate**) to complete sign-in in the browser, then run `/lusor:setup` again. Never ask the user to paste an API key or password into chat.
3. If `lusor_list_phones` returns no connected phones, follow the `phone-setup` skill: ask whether they want to connect an iPhone or Android, then call `lusor_connect_phone` with `platform: "iphone"` or `"android"` and guide them through the steps until the phone shows online.
4. Once at least one phone is connected and online, list the connected phones and tell the user which commands are ready: `/lusor:agent`, `/lusor:scrape`, `/lusor:map`, `/lusor:crawl`, and `/lusor:interact`. Plain requests work too; the `lusor` skill picks the right tool automatically.
