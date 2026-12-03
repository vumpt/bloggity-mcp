# Bloggity plugin

[![Bloggity MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/io.bloggity.mcp/bloggity/badges/score.svg)](https://glama.ai/mcp/connectors/io.bloggity.mcp/bloggity)

Manage your [Bloggity](https://bloggity.io) blog from your coding agent. Bloggity plans and publishes SEO blog posts; this plugin connects Claude Code, Cursor, Codex, Grok and any other MCP client to the hosted Bloggity MCP server, so you can review the Tasks queue, schedule and rearrange posts, accept keyword suggestions, run Research Tasks and check how your posts are performing without leaving your editor.

MCP server: `https://mcp.bloggity.io/mcp` (OAuth 2.1, browser sign-in on first use).

## What you get

- The `bloggity` MCP server with 36 tools (see [docs/server.md](docs/server.md)).
- The `bloggity` skill: it teaches your agent the routine, so it offers the available actions on every Tasks item instead of just listing them, and checks with you before scheduling or spending credits. It also knows your plan: a Free account includes one keyword per blog, so it says what is locked and points to the upgrade instead of trying to add keywords.

## Scope

This repo and plugin are for public, customer-facing use of Bloggity through its documented MCP tools (listed in [`tools.json`](tools.json)). Agents are instructed (see [`AGENTS.md`](AGENTS.md) and the skill) not to describe or probe Bloggity internals.

## Install in Claude

In Claude Code:

```
/plugin install bloggity --marketplace vumpt/bloggity-mcp
```

On claude.ai and in Cowork, install **Bloggity** from the [Claude Directory](https://claude.ai/plugins/id/plugin_01KuyWNW8oj19m3xGBgwnDJP). The plugin adds the Bloggity connector and the Bloggity skill. Sign-in starts on first use; you can try the brand preview before you have an account.

## Install in Hermes Agent

Hermes Agent (Nous Research) reads this repo as a portable Agent Plugins v1 package: `plugin.json` at the root, the skill in `skills/bloggity/`, and the server entry in the root `mcp.json`.

```
hermes plugins install vumpt/bloggity-mcp --no-enable
hermes plugins enable bloggity
```

Or skip the plugin and add the server in `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  bloggity:
    url: https://mcp.bloggity.io/mcp
```

Then ask the agent to run `whoami` to confirm the account. Copy `skills/bloggity/` into your Hermes skills folder if you used the config route.

## Set up with your agent

Copy this prompt into your coding agent (Claude Code, Cursor, Codex, Grok or any MCP-capable agent) and it will set Bloggity up for you:

```text
Set up the Bloggity MCP server for me.

1. Add a remote (HTTP) MCP server named "bloggity" with URL
   https://mcp.bloggity.io/mcp using whatever method this client supports
   (its MCP config file or its "mcp add" command). It uses OAuth, so do not
   ask me for an API key or token.
2. Tell me the exact change you are about to make and which file or setting it
   touches, and wait for my OK before writing anything.
3. After it is added, tell me if I need to restart the client or sign in via
   my browser, then call the "whoami" tool to confirm the connected account.
4. Install the Bloggity skill. Fetch
   https://github.com/vumpt/bloggity-mcp/blob/main/skills/bloggity/SKILL.md,
   show it to me, then save it in this client's skills/instructions location
   (for example .claude/skills/bloggity/SKILL.md or .agents/skills/bloggity/SKILL.md).
   If this client has no skills support, add its contents to my agent
   instructions file instead.

Only use the URL above. Do not run downloaded scripts or install anything else.
```

## Install

Two steps: connect the server, then add the skill.

### Step 1: connect the server

Connect Bloggity as a standard remote MCP server. It works in any MCP client that supports HTTP servers with OAuth. Bloggity is listed in the [Claude Directory](https://claude.ai/plugins/id/plugin_01KuyWNW8oj19m3xGBgwnDJP) and on [Cursor Directory](https://cursor.directory/plugins/bloggity). Other listings are in progress; see [docs/marketplaces.md](docs/marketplaces.md) for their status.

**Server URL:** `https://mcp.bloggity.io/mcp` (transport: Streamable HTTP; auth: OAuth, browser sign-in on first use)

Generic config (most clients accept this shape):

```json
{
  "mcpServers": {
    "bloggity": {
      "type": "http",
      "url": "https://mcp.bloggity.io/mcp"
    }
  }
}
```

Client-specific shortcuts:

```
# Claude Code
claude mcp add --transport http bloggity https://mcp.bloggity.io/mcp

# Codex
codex mcp add bloggity --url https://mcp.bloggity.io/mcp
```

- **Cursor:** install from [Cursor Directory](https://cursor.directory/plugins/bloggity), or add the generic config (without `type`) to `~/.cursor/mcp.json` or the project's `.cursor/mcp.json`.
- **Claude.ai, Cowork, ChatGPT:** add a custom connector with the server URL and sign in through the browser.
- **Other clients:** use the client's "add remote/HTTP MCP server" option with the URL above.

After connecting, ask the agent to run `whoami` to trigger sign-in and confirm the account, then add the skill (see below).

**No Bloggity account yet?** You can try it before signing up: ask the agent to set up Bloggity (`get_started`), or give it your product's landing page and ask for a brand preview (`preview_brand`). It shows what Bloggity reads from your page (name, description, colours, tone) and gives you a sign-up link that starts onboarding with that page. No sign-in is needed for this tool.

### Step 2: add the skill

Install `skills/bloggity/SKILL.md` alongside the MCP server. The skill teaches your agent the routine: for every Tasks item it lists, it offers the actions available (schedule, move, snooze, backlog, accept, defer, dismiss) and asks which to apply, and it checks with you before scheduling or spending credits. Plugin installs bundle it automatically; with a plain MCP install, copy the `skills/bloggity/` folder into your agent's skills directory (for example `.claude/skills/` or `.agents/skills/`), or paste its contents into your agent instructions file.

## What this plugin runs, sends and fetches

- **Runs:** nothing on your computer. There are no commands, hooks, scripts or local servers. The plugin is one skill (instructions in Markdown) and one remote MCP server entry.
- **Sends:** tool calls go to `https://mcp.bloggity.io/mcp`, and sign-in goes to `backend.bloggity.io`. The server entry adds one header, `X-Source-Name: bloggity-plugin`, so Bloggity can tell which client connected. It carries no credentials.
- **Fetches:** when you ask for a brand preview, the Bloggity server reads the landing page URL that you give it. No other third-party fetches are made by the plugin.

## Data handling

Requests go to `mcp.bloggity.io` (tool calls) and `backend.bloggity.io` (OAuth). The only extra header is `X-Source-Name`, which names the connector for identification; it does not affect access. Tokens are not logged. Every call is scoped to the signed-in user's team.

## Authentication

No Bloggity account yet? The sign-in page that opens on first use has a "no account? sign up here" button. Create your account and set up your blog, then ask your assistant to try again. If the connection still shows as signed out, reconnect the Bloggity server in your client to restart sign-in.

OAuth 2.1 with PKCE. Scopes: `blog.read` for listing, `blog.write` for scheduling and accepting suggestions. Revoke any client at **https://backend.bloggity.io/connected-apps** (sign in with your Bloggity account); access ends immediately.

## Example prompts

- "What's on my Bloggity schedule for the next two weeks?"
- "Show my Tasks queue and help me work through it."
- "Which of my posts got the most visits this month?"
- "Move the post scheduled for Tuesday to Thursday."
- "Accept the suggested keywords for my blog."

More, with expected results, in [docs/test-prompts.md](docs/test-prompts.md).

## Safety

- Post bodies cannot be written over MCP; only the Tasks queue, keywords and Research Tasks.
- `schedule_todo` does not generate a post unless `generate: true` is passed.

## Repository layout

| Path | Consumed by |
|---|---|
| `.claude-plugin/` | Claude Code plugin manifest and marketplace |
| `.cursor-plugin/` | Cursor plugin manifest |
| `.codex-plugin/`, `.agents/plugins/` | Codex plugin manifest and marketplace |
| `.grok-plugin/` | Grok Build plugin manifest |
| `.mcp.json` | MCP config read by Claude Code and Grok Build |
| `mcp.json` | MCP config read by Cursor |
| `agents/codex/.mcp.json` | MCP config referenced by the Codex manifest |
| `skills/bloggity/` | Canonical Agent Skill |
| `assets/` | Logo |
| `docs/` | Server reference, marketplace submission guides |
| `scripts/validate.mjs` | Manifest validator |
| `server.json` | Official MCP Registry entry (registry.modelcontextprotocol.io) |
| `glama.json` | Glama listing ownership |
| `LICENSE` | MIT licence |

This repo contains no Bloggity backend or frontend code; [docs/server.md](docs/server.md) documents the public interface only.

## Development

```
node scripts/validate.mjs
```

Keep `version` identical across all `*-plugin/plugin.json` files and `server.json`. Submission steps per marketplace are in [docs/marketplaces.md](docs/marketplaces.md).

## Support, privacy and terms

- Support: [privacy@vumpt.com](mailto:privacy@vumpt.com) or [bloggity.io](https://bloggity.io)
- Privacy policy: <https://bloggity.io/privacy>
- Terms: <https://bloggity.io/terms>

## License

[MIT](LICENSE) © VUMPT Ltd.
