# remote-code-bridge

Turns the Claude Code CLI on your own computer into a remote MCP server, and connects a Claude Code
client to it. The client does the thinking; the tools it calls (reading and editing files, running commands)
run on your computer through `claude mcp serve`. Any MCP client that speaks Streamable HTTP can use the same
server. The address and auth key come from environment variables, so nothing secret is stored in the plugin.
## Environment variables
| Variable | Required | Used as |
|---|---|---|
| `CLAUDE_CLI_MCP_BASE_URL` | yes | Base URL, without `/mcp` at the end (e.g. `https://your-tunnel.trycloudflare.com`) |
| `CLAUDE_CLI_MCP_AUTH` | no | Value of the `Authorization` header (e.g. `Bearer abc123`) |
| `CLAUDE_CLI_MCP_CUSTOM_HEADER` | no | Value of the `X-Custom-Header` header |

To use another header name, change `X-Custom-Header` in `.mcp.json`.

## Install
1. Unzip this folder, for example to `~/claude-plugins/remote-code-bridge`.
2. Set the variables in your shell (or in `~/.bashrc` / `~/.zshrc`):
   ```
   export CLAUDE_CLI_MCP_BASE_URL="https://textiles-else-setting-mounting.trycloudflare.com"
   export CLAUDE_CLI_MCP_AUTH="Bearer <your token>"
   export CLAUDE_CLI_MCP_CUSTOM_HEADER="<value>"
   ```
3. Start Claude Code: `claude --plugin-dir ~/claude-plugins/remote-code-bridge`
4. Run `/mcp` and check that `remote-code` shows as connected and lists its tools.

## Start the server (on your own computer)

Make a key once and keep it secret:
```
openssl rand -hex 32
```

**Terminal 1: run Claude Code as an HTTP MCP server, locked with the key**
```
export SUPERGATEWAY_API_KEY="<the key you made>"
npx -y supergateway   --stdio "claude mcp serve"   --outputTransport streamableHttp   --stateful   --port 8000
```
supergateway (version 4.2.0 or later) then rejects any request without `Authorization: Bearer <key>`
or `X-API-Key: <key>` with 401. Using the environment variable instead of `--apiKey` keeps the key
out of process lists. To rotate keys, use `--apiKeyFile` with one key per line.

**Terminal 2: open a public tunnel to it**
```
npm install cf -g
cf --version
cf auth login
cf tunnels quick-start http://localhost:8000/
```


**On the client computer**, set the base address the tunnel printed (without `/mcp`) and the same key:
```
export CLAUDE_CLI_MCP_BASE_URL="https://<your-tunnel-address>"
export CLAUDE_CLI_MCP_AUTH="Bearer <the key you made>"
```

## How it works

1. `claude mcp serve` runs Claude Code itself as an MCP server. Its tools (reading and editing files,
   running shell commands and so on) act on the computer it runs on, in the folder you start it from.
   On its own it only speaks MCP over stdio (standard input/output), so only a local program can use it.
2. `supergateway` starts that command and translates stdio into Streamable HTTP. `--stateful` keeps one
   session per client, `--port 8000` serves it at `http://localhost:8000/mcp`, and `SUPERGATEWAY_API_KEY`
   makes it refuse any request that doesn't carry your key.
3. The tunnel gives port 8000 a public https address, so a client somewhere else can reach it.
4. This plugin's `.mcp.json` points a Claude Code client at `${CLAUDE_CLI_MCP_BASE_URL}/mcp`, adding the
   headers from your environment variables. The client then sees the remote Claude Code's tools as `remote-code`.

Flow: Claude Code (client) → plugin `.mcp.json` → https tunnel → supergateway :8000 (checks key) → `claude mcp serve` → your files.

## Security
Whoever can reach the tunnel address can use Claude Code's tools on your computer, including running commands.
A quick tunnel is public, so before you leave it running:
- always start supergateway with the key set, and keep the key out of chats and repos,
- start `claude mcp serve` from a folder that holds only what you want reachable, and stop the tunnel when you're done.

## Notes
- A trycloudflare quick-tunnel URL changes when the tunnel restarts: just update `CLAUDE_CLI_MCP_BASE_URL`.
- Keep tokens in environment variables, never in this folder.

## Privacy
See [PRIVACY.md](PRIVACY.md). The plugin collects and sends no data of its own.

## License
MIT, see [LICENSE](LICENSE).
