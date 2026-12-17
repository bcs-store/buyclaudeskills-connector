# Installing the BuyClaudeSkills MCP server

BuyClaudeSkills is a **remote** MCP server. There is nothing to download, build or run locally, and no API key or environment variable is needed.

- Server URL: `https://buyclaudeskills.ai/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with PKCE. The server supports dynamic client registration (DCR), so the client registers itself.

## Steps for Cline

1. Add this entry to the MCP settings file (`cline_mcp_settings.json`), keeping any servers already there:

```json
{
  "mcpServers": {
    "BuyClaudeSkills": {
      "type": "streamableHttp",
      "url": "https://buyclaudeskills.ai/mcp"
    }
  }
}
```

2. The server answers `401` until the user signs in. In the MCP Servers panel, BuyClaudeSkills shows **Authenticate**: ask the user to click it. Their browser opens the BuyClaudeSkills sign-in page; they sign in with their email (a one-time code is sent) and click **Allow**.
3. After sign-in the tools load. Check that `search_skills`, `get_skill` and `load_skill` are listed.
4. Test with `search_skills` and a query such as `meeting minutes`.

Do not create API keys, clone repositories or install packages: none are needed. Purchases and paid tools always need the user's explicit yes to the price.
