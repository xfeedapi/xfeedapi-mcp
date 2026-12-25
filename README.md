# xfeedapi-mcp

[![Glama MCP](https://glama.ai/mcp/servers/xfeedapi/xfeedapi-mcp/badge)](https://glama.ai/mcp/servers/xfeedapi/xfeedapi-mcp)
[![npm version](https://img.shields.io/npm/v/xfeedapi-mcp.svg)](https://www.npmjs.com/package/xfeedapi-mcp)
[![Context7](https://img.shields.io/badge/Context7-Indexed-0ea5e9)](https://context7.com/xfeedapi/xfeedapi-mcp)
[![MCPVault](https://img.shields.io/badge/MCPVault-Verified-10b981)](https://mcpvault.io/servers/xfeedapi-mcp)
[![DevHunt](https://img.shields.io/badge/DevHunt-Featured-f97316)](https://devhunt.org/tool/xfeedapi)
[![CI](https://github.com/xfeedapi/xfeedapi-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/xfeedapi/xfeedapi-mcp/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

MCP server, CLI, and agent skills for [XFeedAPI](https://xfeedapi.com): read public X (Twitter) profiles, timelines, advanced search, tweets by ID, replies, followers, trends, and List timelines from Claude, Cursor, Windsurf, OpenClaw, Codex, or any MCP client.

- **Stdio proxy** to the hosted XFeedAPI MCP server (`https://mcp.xfeedapi.com/mcp`). Tool names, schemas, and descriptions come straight from the hosted `tools/list`, so they never drift.
- **CLI** (`xfeedapi`) for the read-only X tools from a terminal or a shell script (9 hosted MCP tools total: free `get_account` + 8 read-only X data tools).
- **Two agent skills** for [skills.sh](https://skills.sh) and [ClawHub](https://clawhub.ai): `x-timeline-search` and `x-profile-followers-audit`.
- Zero runtime dependencies. Node 18+. MIT.

Get an `xf_` API key at <https://xfeedapi.com/sign-up> (free trial, no credit card). Pricing: <https://xfeedapi.com/pricing>.

## Tools

All tools are read-only.

| Tool | Gateway endpoint | What it returns |
| --- | --- | --- |
| `get_account` | account metadata (0 credits) | Credit balance, QPS/search tier limits, and key validity |
| `get_user_profile` | `/twitter/user/info` | Public profile metadata, follower counts, verification state |
| `get_user_tweets` | `/twitter/user/last_tweets` | Recent posts from a user timeline, optional replies, cursor pagination |
| `search_tweets` | `/twitter/tweet/advanced_search` | X advanced search ordered by Latest or Top |
| `get_tweets_by_ids` | `/twitter/tweets` | Up to 50 hydrated posts by comma-separated IDs |
| `get_tweet_replies` | `/twitter/tweet/replies` | Direct replies to a post, by Recency, Relevance, Latest, or Likes |
| `get_user_followers` | `/twitter/user/followers` | Public followers, up to 100 per page |
| `get_trends` | `/twitter/trends` | Trending topics by tab (trending, news, sports, entertainment) |
| `get_list_tweets` | `/twitter/list/tweets` | Recent posts from members of an X List |

The 8 X data tools accept `fresh: true` to bypass the gateway cache (`get_account` takes no arguments and costs 0 credits). Cached responses (`X-Cache: HIT`) cost 50% of the base credits; errors cost 0.

## Use the hosted server directly

Most clients can connect to the hosted Streamable HTTP endpoint without this package:

```bash
claude mcp add --transport http xfeedapi https://mcp.xfeedapi.com/mcp \
  --header "X-API-Key: $XFEEDAPI_API_KEY"
```

```json
{
  "mcpServers": {
    "xfeedapi": {
      "url": "https://mcp.xfeedapi.com/mcp",
      "headers": { "X-API-Key": "xf_live_your_key_here" }
    }
  }
}
```

More client configs (Cursor, Windsurf, Claude Desktop, OpenClaw, Meta Muse): <https://xfeedapi.com/docs/hosted-mcp>.

## Migrating from twitterapi.io (HTTP 410)

`api.twitterapi.io` and `mcp.twitterapi.io` permanently discontinued service on December 19, 2026 (`HTTP 410 Gone`, `service_discontinued`). Replace your MCP server URL and key with XFeedAPI for read-only public X tools:

```bash
claude mcp add --transport http xfeedapi https://mcp.xfeedapi.com/mcp \
  --header "X-API-Key: $XFEEDAPI_API_KEY"
```

```json
{
  "mcpServers": {
    "xfeedapi": {
      "url": "https://mcp.xfeedapi.com/mcp",
      "headers": { "X-API-Key": "xf_live_your_key_here" }
    }
  }
}
```

- **Scope & roadmap:** All 9 live MCP tools (free `get_account` + 8 public X data tools: `get_user_profile`, `get_user_tweets`, `search_tweets`, `get_tweets_by_ids`, `get_tweet_replies`, `get_user_followers`, `get_trends`, `get_list_tweets`) replace `https://mcp.twitterapi.io/mcp` with zero cookies required. Managed real-time Author & Keyword Webhooks and SSE/WebSocket streams are in active V2 development (launching soon).
- **Full REST compatibility:** 37 `/twitter/*` routes at `https://api.xfeedapi.com` (`5,000` free trial credits, no card, `0.2 QPS`, `5` search calls/day; paid `$0.120/1K` timelines, `$0.100/1K` batch IDs, `$0.250/1K` search, `$0.180/1K` single profiles, `$0.030/1K` batch profiles & followers, `4–20 QPS`; Whop Card/Apple Pay, direct Alipay CNY, NOWPayments Crypto `+5%`, `+10%` first top-up bonus on `$25+` up to `250,000` cr, accountless x402 Base USDC).
- **Guides:** [n8n, Dify & MCP Migration](https://xfeedapi.com/docs/n8n-dify-twitter-api-migration) · [Agent Playbook (`/migrate.md`)](https://xfeedapi.com/migrate.md) · [Compare Alternatives (`/vs`)](https://xfeedapi.com/vs) · [Full Migration Guide](https://xfeedapi.com/docs/twitterapi-io-migration)

## Use the stdio proxy

For clients that only speak stdio:

```json
{
  "mcpServers": {
    "xfeedapi": {
      "command": "npx",
      "args": ["-y", "xfeedapi-mcp"],
      "env": { "XFEEDAPI_API_KEY": "xf_live_your_key_here" }
    }
  }
}
```

Without `XFEEDAPI_API_KEY`, `tools/list` still works and tool calls return sign-up guidance instead of data.

Docker:

```bash
docker build -t xfeedapi-mcp .
docker run -i --rm -e XFEEDAPI_API_KEY xfeedapi-mcp
```

## CLI

```bash
export XFEEDAPI_API_KEY=xf_live_...
npx -y --package=xfeedapi-mcp xfeedapi account
npx -y --package=xfeedapi-mcp xfeedapi profile openai
npx -y --package=xfeedapi-mcp xfeedapi tweets vercel --replies
npx -y --package=xfeedapi-mcp xfeedapi search "from:openai lang:en" --top
npx -y --package=xfeedapi-mcp xfeedapi replies 1891234567890123456 --sort Likes
npx -y --package=xfeedapi-mcp xfeedapi followers vercel --page-size 100
npx -y --package=xfeedapi-mcp xfeedapi trends --tab news
npx -y --package=xfeedapi-mcp xfeedapi list 1234567890 --json
```

`--cursor <next_cursor>` continues pagination, `--fresh` skips the cache, `--json` prints the full payload. Run `xfeedapi --help` for everything.

## Agent skills

```bash
npx skills add xfeedapi/xfeedapi-mcp --list
npx skills add xfeedapi/xfeedapi-mcp --skill x-timeline-search
npx skills add xfeedapi/xfeedapi-mcp --skill x-profile-followers-audit
```

| Skill | For |
| --- | --- |
| [`x-timeline-search`](skills/x-timeline-search/SKILL.md) | Topic and brand monitoring, account and List timelines, reply threads, trends |
| [`x-profile-followers-audit`](skills/x-profile-followers-audit/SKILL.md) | Influencer vetting, competitor audience sampling, account comparison |

Both skills carry the published credit rates, pagination stop rules, and untrusted-data rules. They contain no credentials.

## Environment

| Variable | Purpose |
| --- | --- |
| `XFEEDAPI_API_KEY` | `xf_` API key. Sent as `Authorization: Bearer` to the hosted server. Never stored. |
| `XFEEDAPI_MCP_URL` | Override the endpoint (default `https://mcp.xfeedapi.com/mcp`). |

## Development

```bash
npm ci
npm run lint
npm run build
npm run parity   # compares the 9 tool names with the live /mcp and server card
```

## Links

- Website: <https://xfeedapi.com> · Docs: <https://xfeedapi.com/docs> · OpenAPI: <https://xfeedapi.com/openapi.json>
- MCP server card: <https://xfeedapi.com/.well-known/mcp/server-card.json>
- Status: <https://xfeedapi.com/status>

XFeedAPI is an independent service and is not affiliated with X Corp. The XFeedAPI product source is closed; this repository holds the open MIT client only.

## License

MIT
