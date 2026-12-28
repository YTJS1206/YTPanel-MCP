# YTPanel MCP

YTPanel MCP Server for AI agents


## Description

`ytpanel-mcp` is a MCP server for YTPanel. After connecting it to an AI agent, you can manage common Minecraft server tasks with simple prompts instead of manually clicking through the panel.

## Usage

### Prerequisites

- A running YTPanel instance
- An enabled YTPanel MCP token
- HTTPS access to your YTPanel endpoint (required for non-local connections)
- Node.js 18+ and npm

### Getting Started

1. Deploy YTPanel and read its [README](https://github.com/YTJS1206/YTPanel#readme).

2. Set up HTTPS for your YTPanel endpoint.

Configure HTTPS with a reverse proxy (for example Nginx/Caddy) or another TLS solution.

> [!IMPORTANT]
> This MCP server only allows:
> - `https://...` for remote hosts
> - `http://localhost` or `http://127.0.0.1` for local-only development
>
> If your server URL is remote and not HTTPS, connection will be rejected.

3. In YTPanel, open the MCP page, generate a new access token, and enable MCP.

4. Install the MCP server.

Add the following config to your MCP client, and modify the arguments to match your setup:

```json
{
  "mcpServer": {
    "ytpanel": {
      "command": "npx",
      "args": [
        "-y",
        "github:YTJS1206/YTPanel-MCP",
        "--server", "...",
        "--token", "..."
      ]
    }
  }
}
```

**Arguments:**
- `--server`: Your YTPanel URL, such as `https://example.com:3000`
- `--token`: Your MCP Access Token generated in the MCP page

## Development

You can run with MCP Inspector for local debugging:

```bash
npm run build
npm run dev
```

This command reads `SERVER` and `TOKEN` from `.env`.

## Security Notes

- Treat the MCP token as a secret.
- Do not commit tokens into Git.
- Rotate the token in YTPanel if you suspect leakage.

## Attribution

This repository is based on [OPanel MCP](https://github.com/opanel-mc/opanel-mcp), licensed under MPL-2.0. This version renames the package to YTPanel MCP; the original copyright and license notices are retained.

## License

[MPL-2.0](./LICENSE)
