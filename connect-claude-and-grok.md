---
description: "Connect Claude Desktop, Grok Build, and Cursor to MemoryString on your Mac, and what to know about privacy."
---

# Connect MemoryString to Claude and Grok

MemoryString has a local MCP server. Claude Desktop, Grok Build, and Cursor on the same Mac can use it to run the app. Leave MemoryString open. The server only listens on your Mac.

For the tools themselves, see [MCP Server](mcp.md).

## Before you connect

1. Open MemoryString.
2. Open **Settings…** (**⌘,**).
3. Turn on **Enable MCP Server**.
4. Click **Copy Client Config**. Use the URL and token from that snippet. The default URL is `http://127.0.0.1:18765/mcp`. If you changed the port, use the URL in the snippet.

## Claude Desktop

Claude Desktop starts a local server as a program. It does not take the HTTP snippet directly. Use the stdio bridge `mcp-remote`. Node.js needs to be installed so `npx` can run it.

1. In Claude Desktop, open **Settings**, then **Developer**, then **Edit Config**.
2. Add this under `mcpServers`. If other servers are already there, add it beside them.

```json
{
  "mcpServers": {
    "memorystring": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "http://127.0.0.1:18765/mcp",
        "--header",
        "Authorization:${MEMORYSTRING_AUTH}"
      ],
      "env": {
        "MEMORYSTRING_AUTH": "Bearer PASTE_TOKEN"
      }
    }
  }
}
```

3. Replace `PASTE_TOKEN` with the token from Copy Client Config. Keep `Authorization:` with no space after the colon.
4. Save, then quit Claude Desktop with **⌘Q** and open it again. Closing the window is not enough.
5. In a new chat, check that MemoryString is listed in the tools menu.

Claude.ai in the browser cannot reach this local server.

## Grok Build

Grok Build on the same Mac can use the URL directly.

In the terminal:

```bash
grok mcp add --transport http memorystring http://127.0.0.1:18765/mcp --header "Authorization: Bearer PASTE_TOKEN"
```

Or add this to `~/.grok/config.toml`:

```toml
[mcp_servers.memorystring]
url = "http://127.0.0.1:18765/mcp"
headers = { Authorization = "Bearer PASTE_TOKEN" }
```

In the Agents Window, add the same server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "memorystring": {
      "url": "http://127.0.0.1:18765/mcp",
      "headers": {
        "Authorization": "Bearer PASTE_TOKEN"
      }
    }
  }
}
```

Replace `PASTE_TOKEN` with the token from Copy Client Config.

Grok Bot runs in the cloud, so it cannot reach the MemoryString server on your Mac. Use Grok Build on the same Mac.

## Cursor

Cursor uses `~/.cursor/mcp.json`, the same file as the Grok Build Agents Window. Paste the JSON above. If Copy Client Config shows a different port, change the URL to match.

## Privacy

If you only use the connection to run MemoryString, telling it which folder or Photos album to use, how long the show should be, which look to apply, and what captions and titles to add, the show stays on your Mac. There is no risk from that.

If you ask the AI to look through your photos or locations itself, that content enters the model's context. You cannot fully control or audit what it does with it.
