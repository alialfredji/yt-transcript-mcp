# yt-transcript-mcp

[![npm version](https://img.shields.io/npm/v/yt-transcript-mcp.svg)](https://www.npmjs.com/package/yt-transcript-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An MCP server that fetches the transcript of a YouTube video.

- For anyone who wants Claude Code, Claude Desktop, OpenCode or another MCP client to read YouTube videos.
- Runs locally over stdio with `npx`, or as a remote HTTP server.
- Uses yt-dlp first and falls back to youtubei.js if that fails.

## Quick start

Claude Code:

```bash
claude mcp add yt-transcript -- npx -y yt-transcript-mcp
```

Claude Desktop: edit `~/Library/Application Support/Claude/claude_desktop_config.json`, then restart the app.

```json
{
  "mcpServers": {
    "yt-transcript": {
      "command": "npx",
      "args": ["-y", "yt-transcript-mcp"]
    }
  }
}
```

OpenCode: edit `~/Library/Application Support/opencode/opencode.json`, then restart.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "yt-transcript": {
      "type": "local",
      "command": ["npx", "-y", "yt-transcript-mcp"],
      "enabled": true
    }
  }
}
```

## Usage

Once connected, the agent has one tool: `get_transcript`.

| Parameter | Required | Default | Description |
| --------- | -------- | ------- | ----------- |
| `url`     | Yes      | -       | YouTube video URL |
| `lang`    | No       | `en`    | Subtitle language code (e.g. `es`, `fr`, `de`, `ja`) |

It returns the video title, the full transcript as plain text, and which method was used.

Things to ask:

- "Get the transcript of https://youtu.be/dQw4w9WgXcQ and summarize it"
- "Fetch the transcript from this video and list the main topics"
- "Get the Spanish transcript (lang: es) for this YouTube link"

## How it works

- yt-dlp (needs Python 3) works best on your own machine.
- youtubei.js is pure JavaScript and works better from cloud servers, where YouTube often blocks yt-dlp.
- Set `TRANSCRIPT_METHOD` to `auto` (default), `ytdlp` or `youtubei` to pick one.

## Local development

```bash
git clone https://github.com/alialfredji/yt-transcript-mcp.git
cd yt-transcript-mcp
npm install
npm run build

# Run in stdio mode (default)
npm start

# Or run in HTTP mode for testing
npm run dev:http
```

## Docs

- [Transcript extraction methods](docs/transcript-methods.md)
- [Remote deployment](docs/deployment.md): Render, Docker Compose, plain Docker.
