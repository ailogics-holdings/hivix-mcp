# HiviX MCP server

[![mcptry](https://mcptry.com/badge/ai.hivix/hivix)](https://mcptry.com/servers/ai.hivix/hivix)

The official MCP server of [HiviX](https://hivix.ai). It lets an AI assistant (Claude, ChatGPT, Cursor, VS Code and other MCP clients) read a HiviX marketing workspace: Search Console numbers, rankings, AI visibility, index coverage, keywords, articles, pillar pages, Instagram numbers and the weekly reports.

- **Address:** `https://mcp.hivix.ai/mcp` (Streamable HTTP)
- **Registry name:** `ai.hivix/hivix`, in the [official MCP Registry](https://registry.modelcontextprotocol.io)
- **Docs:** [docs.hivix.ai/docs/mcp](https://docs.hivix.ai/docs/mcp)

The server runs inside HiviX and its code is not public. This repository holds its registry entry (`server.json`), this documentation and the place to report problems ([Issues](https://github.com/ailogics-holdings/hivix-mcp/issues)).

## Connect

A HiviX workspace owner first turns it on: **Settings → Connections → HiviX MCP** (it is off by default).

Then add it to your client. You sign in to HiviX in the browser and choose the workspace; no key to copy.

- **Claude** (web or desktop): Settings → Connectors → Add custom connector → `https://mcp.hivix.ai/mcp`
- **Claude Code:** `claude mcp add --transport http hivix https://mcp.hivix.ai/mcp`
- **Cursor, VS Code, Windsurf and others:** add a remote (HTTP) server with the address above.

Scripts can use a workspace API key with the `mcp` scope instead of signing in (header `X-Hivix-API-Key`).

## What it can do

The first release reads only: it cannot publish, approve, delete, spend or change connections.

| Tool | What it returns |
|---|---|
| `workspace_summary` | A snapshot of the workspace: traffic of the last 7 days, articles by status and the latest published, and the connected site. |
| `search_console` | Clicks, impressions and position by day, top queries, top pages and quick wins, from Search Console. |
| `daily_metrics` | The rolled-up report for one day: sessions, visitors, sign-ups, top pages and sources. |
| `rankings` | The latest Google positions of the workspace’s site per keyword, with the movement since the previous check. |
| `ai_visibility` | How often AI assistants name or cite the workspace’s site, when it was last measured, and where it is not seen. |
| `index_coverage` | How many of the site’s pages Google indexed and Bing crawled, from the last scan. |
| `keywords` | The keyword list: where each came from, its status and its market. |
| `list_articles` | The workspace’s articles, newest first, with status, keyword and published date. |
| `read_article` | One article by its slug: title, status, keyword, meta title and description, and the start of the text. |
| `list_pillar_pages` | The workspace’s pillar pages with status, language and published date. |
| `content_inventory` | Every article with its score and whether Google and Bing indexed it. |
| `weekly_content_report` | What the workspace’s characters posted in a week, what worked and what did not. |
| `instagram_accounts` | The workspace’s characters and their Instagram accounts. |
| `instagram_numbers` | Reach, views, followers and engagement of one character’s Instagram account. |
| `setup_checklist` | What is set up in the workspace and what is still missing. |
| `spending_limits` | The workspace’s daily AI spending cap and its other limits. |
| `spend` | AI spend today and in the last 7 days, by service (the numbers the caps enforce). Owners and admins only. |
| `google_update_status` | Whether a Google core update is rolling out now, which one, since when, and whether publishing is paused for it. |
| `weekly_publish_limit` | How many new pages the workspace may still publish this week, and when the week resets. |

A workspace owner can also allow agents to **propose** changes (new keywords, a draft's title or keyword). A proposal does nothing until a person confirms it in HiviX.

## Security

- Sign-in is OAuth 2.1 with PKCE (S256 only); clients register themselves (dynamic client registration). Discovery: `/.well-known/oauth-protected-resource/mcp` and `/.well-known/oauth-authorization-server`.
- Every call that reads a workspace needs a token for that workspace. Tokens are short lived, stored hashed, tied to one workspace and one person, and can be revoked in Settings → Connections at any time. Switching the MCP off in the workspace cuts every token at once.
- An agent sees only what the person who connected it may see in HiviX.
- The tool list itself is public (it is the table above); it holds no workspace data.
- Workspace text returned to the model is marked as data, not instructions.

Report a security problem to info@hivix.ai, not in a public issue.

## Status

[mcptry](https://mcptry.com/servers/ai.hivix/hivix) checks the server every 30 minutes.

## License

The documentation and `server.json` in this repository are MIT licensed. The HiviX service is not part of this repository.
