# Psephology.AI MCP

Look up UK election results, candidates, parties and council control.

Look up UK election results, candidates, parties and council control. Browse election history and by-election records with a consistent source for public data. A signed-in account is required. Existing Council Portfolio access is required for portfolio lookups. The connector is read-only.

This repository is a listing and connection guide for the hosted Psephology.AI MCP server. It contains no application source code.

## Connect

- **Remote MCP URL:** `https://psephology.ai/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 (authorization code + PKCE) with Dynamic Client Registration. No API key. Sign in with your Psephology.AI account when your AI tool asks.
- **Account:** A signed-in Psephology.AI account is required. Council Portfolio lookups need existing Council Portfolio access.
- **Website / docs:** https://psephology.ai
- **Privacy:** https://psephology.ai/privacy
- **Terms:** https://psephology.ai/terms/data

### Cursor

Add to `~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`), or install the plugin from this repository:

```json
{
  "mcpServers": {
    "psephology-ai": {
      "url": "https://psephology.ai/mcp"
    }
  }
}
```

### Grok / Grok Bot

Add a custom MCP connector / plugin with the server URL `https://psephology.ai/mcp`, then complete the sign-in prompt.

### ChatGPT

In ChatGPT, add a custom connector (Plugins) with the server URL `https://psephology.ai/mcp`, choose OAuth, then sign in and approve access.

## Example prompts

- List UK general elections from 2015 through 2024 in the Psephology dataset.
- Find the 2024 UK general election result for Holborn and St Pancras, including the winning candidate and vote count.
- What does Psephology show for Nottingham City Council's 2026 control?

## Demo video

https://psephology.ai/demo/psephology-ai-chatgpt-demo.mp4

## License

MIT. The files in this repository (manifests, configuration and documentation) are MIT licensed. The hosted Psephology.AI service itself is a commercial product of BrellaCo and is governed by its own terms.
