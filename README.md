# Hjarni Notes & Memory for Antigravity

[Hjarni](https://hjarni.com) is a Markdown knowledge base with a built-in MCP server. Your notes, your AI's memory.

Connect your Hjarni account to search what you have saved, bring relevant project context into a session, and create or update notes when you ask.

## What is included

- **MCP server (`hjarni`)**: connects to `https://hjarni.com/mcp` over Streamable HTTP. You sign in with your Hjarni account (OAuth); there is no API key to manage.
- **Skills**:
  - `hjarni-get-started`: guided setup that saves your first note and shows you how to recall it.
  - `hjarni-recall`: searches and reads relevant context from your notes, folders and AI instructions.
  - `hjarni-remember`: saves or updates decisions, findings and conventions as Markdown notes.
  - `hjarni-runbook`: documents a finished troubleshooting or setup session as a reusable runbook.
  - `hjarni-session-log`: records a short summary of a work session, including dead ends and follow-ups.

## Setup

1. Install the plugin:

   ```bash
   agy plugin install https://github.com/hjarni/antigravity-plugin
   ```

2. Sign in to Hjarni:
   - **CLI:** open `/plugin`, expand **hjarni** under Installed and choose **Sign in**.
   - **Antigravity app:** go to **Customizations → Installed → MCP Servers** and click **Authenticate** next to hjarni.

   Finish the sign-in in your browser, and paste the authorization code back into Antigravity if it asks for one. On the consent screen you can grant full access, or limit the connection to specific folders or to read-only.
3. Try a starter prompt: `Hjarni, help me get started. Ask me a few questions about who I am and how I work, then save my first note.`

Don't have an account yet? [Sign up for Hjarni](https://hjarni.com). The free plan includes the MCP server.

### MCP server only

To connect Hjarni without the skills, add just the server:

```bash
agy mcp add hjarni https://hjarni.com/mcp
```

Or add it under `mcpServers` in `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "hjarni": {
      "serverUrl": "https://hjarni.com/mcp"
    }
  }
}
```

## Links

- Setup guide: https://hjarni.com/for/antigravity
- MCP reference: https://hjarni.com/docs/mcp
- Privacy policy: https://hjarni.com/privacy
- Terms of service: https://hjarni.com/terms
- Support: open an issue in this repository

## License

MIT
