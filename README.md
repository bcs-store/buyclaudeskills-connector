# BuyClaudeSkills connector for Claude

A remote MCP server that lets Claude find and load verified skills while you work. You describe the task; Claude searches the catalogue, picks the right skill, tells you which one it is using and follows it. Nothing to download or install, and you always get the latest version of each skill.

**Connector address**

```
https://buyclaudeskills.ai/mcp
```

Setup guide: https://buyclaudeskills.ai/connect

## 10 free skills of your choice

Every account can unlock **10 skills for free**, chosen by you from the shop's own catalogue. Just ask Claude for a task: when a skill fits and you still have free picks, Claude offers it and adds it to your account only after you say yes. A free skill stays yours, with its updates.

You can earn more free skills by completing your profile and inviting friends. Free skills are used through the connector.

With the All Skills membership, Claude can load every skill in the catalogue, in every conversation.

## Add it to Claude

**Claude on the web, desktop and mobile**

1. Open Customize, then Connectors, and choose Add custom connector.
2. Name it BuyClaudeSkills and paste `https://buyclaudeskills.ai/mcp`.
3. Click Add, then Connect, sign in with your email and click Allow.
4. In a chat, make sure the connector is on and describe your task.

On a Team or Enterprise plan, an Owner adds the connector once in Organization settings, then Connectors.

**Claude Code**

```
claude mcp add --transport http buyclaudeskills https://buyclaudeskills.ai/mcp
```

Then type `/mcp` and choose BuyClaudeSkills to sign in.

## What Claude can do with it

- Search the catalogue and see a skill's details
- Load a skill you own, or any skill with the membership
- Unlock one of your 10 free skills (only after you say yes)
- Check your library, balance and membership
- Rate a skill you used

Claude always asks before spending anything: purchases and paid tools need your explicit yes to the price.

## Use cases

- Meeting notes into minutes with owners and deadlines
- Contracts, proposals and reports with a fixed structure
- Marketing copy, product listings and campaign plans
- Data cleanup, spreadsheets and analysis routines
- Code review checklists and documentation

## Privacy

The connector receives only the request Claude sends to it (for example, the task to search for). It does not read your conversations. Skills used through the connector are licensed for use inside Claude only.

Terms: https://buyclaudeskills.ai/legal/terms · Privacy: https://buyclaudeskills.ai/legal/privacy · Contact: buyclaudeskills@buyclaudeskills.ai

---

BuyClaudeSkills is an independent shop and is not affiliated with Anthropic. Claude is a trademark of Anthropic.

## En español

Conector MCP remoto para Claude: Claude busca y carga skills verificadas mientras trabajas. Dirección: `https://buyclaudeskills.ai/mcp`. Cada cuenta puede elegir **10 skills gratis** del catálogo de la tienda; Claude te las ofrece y solo las añade cuando dices que sí. Guía: https://buyclaudeskills.ai/connect
