# BuyClaudeSkills connector for Claude

A remote MCP server that lets Claude find and load verified skills while you work. You describe the task; Claude searches the catalogue, picks the right skill, tells you which one it is using and follows it. Nothing to download or install, and you always get the latest version of each skill.

**Connector address**

```
https://buyclaudeskills.ai/mcp
```

Transport: Streamable HTTP. Sign-in: OAuth 2.1 with PKCE. The server supports Claude's client ID metadata document (CIMD) and dynamic client registration (DCR), so you do not need your own OAuth client.

Setup guide: https://buyclaudeskills.ai/connect

## A free month with every skill

Every account gets a **free month**: for 30 days from the first use of the connector, Claude can use every skill of the shop's own catalogue, with nothing to choose. Skills by independent developers are included only if their developer chose to. Skills are used inside Claude through the connector and are never downloads.

After the free month, what you buy keeps working and each purchase lets you choose 3 free skills (a pack counts as one purchase). You can also earn free skills by using the connector, rating skills you used, inviting friends, following the shop and doing voluntary tasks; those count while you accept our emails. Up to 12 free skills in total.

With the All Skills membership, Claude can load every skill in the catalogue, in every conversation. Your first membership has 10 % off its first year.

## Add it to Claude

**Claude on the web, desktop and mobile**

1. Go to Customize > Connectors (claude.ai/customize/connectors), click **+ Add** and choose **Add custom connector**.
2. Paste `https://buyclaudeskills.ai/mcp` and click **Continue**. Claude fills in the name.
3. Under **Sign-in method** choose **OAuth**. For the OAuth client, leave **Claude's OAuth client (CIMD)**, the recommended option; **automatic registration (DCR)** also works. Do not choose "your own OAuth client".
4. Click **Add**, then **Connect**. Sign in to BuyClaudeSkills with your email and click **Allow**.
5. In a chat, click **+**, then **Connectors**, turn BuyClaudeSkills on and describe your task.

**Team or Enterprise:** an Owner adds it once in Organization settings > Connectors > **Add** > **Custom** > **Web**, with the same address and sign-in method. Each member then finds it in Customize > Connectors with the **Custom** label and clicks **Connect** with their own BuyClaudeSkills account.

**Claude Code**

```
claude mcp add --transport http buyclaudeskills https://buyclaudeskills.ai/mcp
```

Then type `/mcp` and choose BuyClaudeSkills to sign in.

**Cline (VS Code)**

Open Cline > MCP Servers > Remote Servers and add:

- Server Name: `BuyClaudeSkills`
- Server URL: `https://buyclaudeskills.ai/mcp`
- Transport: Streamable HTTP

Or add it to `cline_mcp_settings.json`:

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

Then click **Authenticate** next to the server: your browser opens to sign in to BuyClaudeSkills (OAuth 2.1 with PKCE and dynamic client registration; no API key needed). Sign in with your email and click **Allow**. The tools (`search_skills`, `get_skill`, `load_skill`...) appear under the server. Step-by-step notes for AI agents: [llms-install.md](llms-install.md).

## What Claude can do with it

- Search the catalogue and see a skill's details
- Load any skill during the free month or with the membership, and always the ones you own
- Choose one of your free skills after the free month (only after you say yes)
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

The connector receives only the request Claude sends to it (for example, the task to search for). It does not read your conversations. Skills used through the connector are licensed for use inside Claude only. One account is for one person: one connected Claude and one signed-in browser at a time.

Terms: https://buyclaudeskills.ai/legal/terms · Privacy: https://buyclaudeskills.ai/legal/privacy · Contact: buyclaudeskills@buyclaudeskills.ai

---

BuyClaudeSkills is an independent shop and is not affiliated with Anthropic. Claude is a trademark of Anthropic.

## En español

Conector MCP remoto para Claude: Claude busca y carga skills verificadas mientras trabajas. Dirección: `https://buyclaudeskills.ai/mcp`. Cada cuenta tiene **un mes gratis** (30 días desde el primer uso del conector) con todas las skills del catálogo propio de la tienda dentro de Claude, sin elegir nada y sin descargas. Después, lo que compras sigue funcionando y con cada compra eliges 3 skills gratis (un pack cuenta como una compra). También puedes ganar skills gratis usando el conector, valorando skills, invitando a amigos, siguiéndonos y con tareas voluntarias, mientras aceptes nuestros correos. En total, hasta 12.

**Cómo añadirlo en Claude:**

1. Ve a Personalizar > Conectores (claude.ai/customize/connectors), pulsa **+ Añadir** y elige **Añadir conector personalizado**.
2. Pega la dirección y pulsa **Continuar**. El nombre lo rellena Claude.
3. En **Método de inicio de sesión** elige **OAuth**. Como cliente, deja **Cliente OAuth de Claude (CIMD)**, que es lo recomendado; **Registro automático (DCR)** también funciona. No elijas «Tu propio cliente OAuth».
4. Pulsa **Agregar** y después **Conectar**. Inicia sesión con tu correo y pulsa **Permitir**.
5. En un chat, pulsa **+** > **Conectores** y activa BuyClaudeSkills.

En Team o Enterprise, un propietario lo añade en Configuración de la organización > Conectores > **Añadir** > **Personalizado** > **Web**; después cada miembro pulsa **Conectar** con su propia cuenta.

Guía: https://buyclaudeskills.ai/connect
