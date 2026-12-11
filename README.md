# SEORec

One MCP for Search Console, Analytics, Ads, Cloudflare, Bing Webmaster, Clarity, and more. Ask what changed, why, and what to fix.

Server address: https://mcp.seorec.com/mcp

The plugin is free. This repository is the public manifest. The server is hosted.

- Website: https://seorec.com
- Documentation: https://seorec.com/mcp
- Sources: https://seorec.com/integrations
- Create an account: https://seorec.com/app/sign-up
- Privacy: https://seorec.com/privacy-policy
- Terms: https://seorec.com/terms-of-use

## Sources

A connected account returns the fields below. One question can read several of them together.

- **Search Console.** Clicks, impressions, CTR, and average position by query, page, country, and device, for web, image, video, news, and Discover. Daily totals, a comparison of two periods, sitemaps with errors and warnings, and index coverage for a URL.
- **Analytics.** Sessions, users, engagement, bounce, and revenue by date, channel, landing page, country, and device. Events, conversions, funnels, custom dimensions, and activity from the last 30 minutes.
- **Ads.** Campaigns, ad groups, keywords, and search terms, with impressions, clicks, spend, conversions, and conversion value. Search impression share, including share lost to budget and share lost to rank. Campaign budgets and bidding strategy.
- **Cloudflare.** Edge requests, cache hit rate, bandwidth, page views, unique visitors, and threats. Status codes, countries, content types, and browsers. Web Analytics adds visits, top pages, referrers, and devices.
- **Bing Webmaster.** Queries, pages, and query-page pairs with clicks, impressions, and position. Ranking and traffic totals, crawl activity, crawl issues, inbound and outbound link counts, the links pointing at one URL, and sitemaps.
- **Clarity.** Sessions, users, devices, browsers, countries, and traffic sources. Pages, referrers, channels, and campaigns. Scroll depth, rage clicks, dead clicks, quick backs, and session duration. JavaScript errors, Core Web Vitals, and session recordings.
- **Sentry.** Releases and when they deployed, issue volume and how many users each issue affects, client-side errors, and web vitals including LCP.
- **OtterlyAI.** Brand coverage, ranks, and sentiment across AI engines. Cited URLs, the prompts that cited them, and the answers collected for those prompts. Recommendations, AI crawler visits by page and by bot, plus crawlability and AI-readiness checks.

## Answers

Ask what changed, and why. Ask it to find issues, brainstorm ideas, and check the best practice for this site. It reads the connected sources together. For a traffic drop it reads Search Console, Analytics, and Clarity, then names the page, the cause, and a next step.

## Tools

The assistant does not load every lookup into the prompt. It lists sources, searches for a name, reads that one schema, and then calls it. Unused schemas never spend tokens.

- `list_integrations`: Which sources this project has. A short list, not their schemas.
- `search_tools`: Find a lookup by what you need. Names and one line each, nothing else.
- `describe_tool`: One schema, loaded only when the assistant is about to use it.
- `call_tool`: Run that lookup. The prompt already holds only this tool.

A name such as `ga__run_report` enters the prompt only for the lookup being called.

## Install

Paste the address. The client opens a sign-in page. Pick the project there.

### Claude Code

```
claude mcp add --transport http seorec https://mcp.seorec.com/mcp
```

Sign in when Claude Code asks, and pick the project.

### Claude

Open Customize → Connectors → Add custom connector. On a Team or Enterprise plan, an Owner adds it under Organization settings → Connectors, and members turn it on.

1. URL: https://mcp.seorec.com/mcp
2. Sign in when Claude asks, and pick the project.

In a chat, open + → Connectors and enable SEORec. Claude names the connector from the project domain, such as SEORec — example.com.

Claude Desktop uses the same address:

```json
{
  "mcpServers": {
    "seorec": {
      "type": "http",
      "url": "https://mcp.seorec.com/mcp"
    }
  }
}
```

### Grok Build (formerly Cursor)

Add this to MCP settings. Use `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` for every project. Then use the sign-in button and pick the project.

```json
{
  "mcpServers": {
    "seorec": {
      "url": "https://mcp.seorec.com/mcp"
    }
  }
}
```

Marketplace installs read `.cursor-plugin/plugin.json` and `mcp.json` in this repository.

### Codex

```
codex mcp add seorec --url https://mcp.seorec.com/mcp
```

Sign in when Codex asks, and pick the project.

### Antigravity

Add this to `~/.gemini/config/mcp_config.json`, or open MCP Servers → Manage MCP Servers → View raw config. Then sign in and pick the project.

```json
{
  "mcpServers": {
    "seorec": {
      "serverUrl": "https://mcp.seorec.com/mcp"
    }
  }
}
```

### Cline

Add this to `cline_mcp_settings.json`. In the Cline panel, open MCP Servers → Configure → Configure MCP Servers. Use `streamableHttp` so Cline speaks the HTTP transport. Sign in when Cline asks, and pick the project.

```json
{
  "mcpServers": {
    "seorec": {
      "type": "streamableHttp",
      "url": "https://mcp.seorec.com/mcp"
    }
  }
}
```

### OpenCode

Add this to `opencode.json` in the project, or to the global config for every project. Sign in when OpenCode asks, and pick the project.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "seorec": {
        "type": "remote",
        "url": "https://mcp.seorec.com/mcp"
      }
    }
  }
}
```

### Other clients

Any client that speaks the HTTP transport can connect to https://mcp.seorec.com/mcp. Paste that address, then use the client’s sign-in and pick the project.

## Test

1. Create an account at https://seorec.com/app/sign-up.
2. Open a project and connect one source. Search Console is enough.
3. Add https://mcp.seorec.com/mcp in the client.
4. Sign in when the client asks, and pick that project.
5. Ask: “What changed in organic traffic over the last 28 days, and which page should I look at first?”

No API key goes in the manifest. The hosted server opens the sign-in page.

## License

MIT. See [LICENSE](LICENSE).
