# Monipix Magic Eraser (`monipix-magic-eraser`)

Surgically erase unwanted objects, watermarks, text, bystanders, and blemishes from photos in chat with Monipix Magic Eraser.

Powered by **Monipix** Remote MCP (`https://magic-eraser.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-magic-eraser-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-magic-eraser-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-magic-eraser": {
      "url": "https://magic-eraser.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Erase the trash can and power lines in the background of this street photo seamlessly`
- `Remove the corner date stamp watermark from this scanned photo without blurring the texture`
- `Open Monipix Magic Eraser Studio to inspect available removal models and my recent erasures`

## Links
- Product page: https://monipix.com/tools/object-remover
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
