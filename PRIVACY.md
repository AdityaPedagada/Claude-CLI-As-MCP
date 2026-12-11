# Privacy policy for remote-code-bridge

This plugin collects, stores and sends no data of its own.

- It only tells Claude Code to connect to the MCP server address you set in `CLAUDE_CLI_MCP_BASE_URL`.
- Requests go straight from your Claude Code to that server, with the headers you set in
  `CLAUDE_CLI_MCP_AUTH` and `CLAUDE_CLI_MCP_CUSTOM_HEADER`. The plugin author never receives them.
- The server is one you run yourself (`claude mcp serve` behind supergateway). What it can read or change
  on that computer is up to how you run it; see the Security section of the README.
- No analytics, tracking or third-party services are built into the plugin.

Contact: open an issue on this plugin's GitHub repository.
