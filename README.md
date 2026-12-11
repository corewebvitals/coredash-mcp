# CoreDash MCP Server

Core Web Vitals from real users, in your AI assistant. Check any site in Google's CrUX before you install anything, add your own site from the chat, then ask which page, LCP element or script to fix first.

The server is hosted at `https://app.coredash.app/api/mcp` (streamable HTTP). There is nothing to install or run. This repo holds the connector docs and the registry manifest.

- CoreDash in the Claude directory: https://claude.ai/directory/connectors/coredash
- Docs and every tool: https://www.coredash.app/core-web-vitals-mcp-server
- How agents sign in: https://www.coredash.app/auth.md

## What CoreDash is

CoreDash is Real User Monitoring (RUM) for Core Web Vitals. A small script on your site measures LCP, INP and CLS, plus FCP and TTFB, from real visitors in Chrome, Safari and Firefox. You split every metric by page, device, country, browser, the LCP element, the script behind a slow interaction and about 40 more dimensions. More at [coredash.app](https://www.coredash.app).

## Connect

### Claude

Add CoreDash from the [Claude directory](https://claude.ai/directory/connectors/coredash), or on claude.ai open Customize, Connectors, Add custom connector, name it CoreDash and paste `https://app.coredash.app/api/mcp`. Sign in to CoreDash and approve. On a Team or Enterprise plan an owner adds the connector first under Organization settings, Connectors.

### Claude Code

```bash
claude mcp add --transport http coredash https://app.coredash.app/api/mcp
```

Run `/mcp` in Claude Code, choose **coredash** and sign in in the browser. For CI or a script without a browser, send a key:

```bash
claude mcp add --transport http coredash https://app.coredash.app/api/mcp \
  --header "Authorization: Bearer cdk_master_your_key"
```

### Gemini CLI

```bash
gemini extensions install https://github.com/corewebvitals/coredash-mcp
```

Start Gemini CLI, run `/mcp auth coredash` and sign in in the browser.

### ChatGPT

Add a custom MCP server in ChatGPT's settings, paste the server URL, choose OAuth and sign in to CoreDash.

### Cursor, VS Code, Windsurf and other clients without OAuth

Cursor reads `~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "coredash": {
      "url": "https://app.coredash.app/api/mcp",
      "headers": { "Authorization": "Bearer cdk_master_your_key" }
    }
  }
}
```

VS Code (`.vscode/mcp.json`) and Windsurf take the same URL and header. Make the key at [app.coredash.app/account/api-keys](https://app.coredash.app/account/api-keys).

### Any other MCP client

Point it at `https://app.coredash.app/api/mcp`. A client with OAuth finds the flow through the `WWW-Authenticate` header on the first `401`: OAuth 2.1 with Dynamic Client Registration and PKCE, scope `mcp:read`. A client without OAuth sends `Authorization: Bearer cdk_master_...`. Details: [auth.md](https://www.coredash.app/auth.md).

## Tools (33)

Without a site in CoreDash:

| Tool | What it does |
|---|---|
| `check_site` | Google's CrUX for any address, mobile and desktop: pass or fail at p75, the share of Good page views and 25 weekly values of history |
| `run_lighthouse` | One Lighthouse test of any page: the score, the LCP element and the failing audits. 3 a day per account |
| `add_site` | Adds the person's site (the assistant asks first) and returns the `<head>` snippet, the WordPress plugin and a prompt for an AI coding tool |
| `install_status` | Whether the script is on the homepage and page views come in |

With a site:

- **Numbers:** `get_summary`, `get_timeseries`, `get_breakdown`, `get_histogram`, `get_phases` (sub-phases of LCP, INP and TTFB), `get_values`, `get_segment_timeseries`, `list_dimensions`, `list_projects`, `list_views`
- **What to fix:** `get_fix_first`, `list_issues`, `get_issue`
- **Releases and budgets:** `list_changes`, `get_change`, `get_release_check`, `list_budgets`
- **CrUX:** `get_crux` (with the day Search Console is expected to show each metric as Good), `get_crux_targets`
- **Lab and traces:** `list_lighthouse_monitors`, `get_lighthouse_monitor`, `get_lighthouse_run`, `start_lighthouse_run`, `get_trace`, `start_trace`
- **Single page views:** `list_deep_scan_views`, `get_deep_scan_view`
- **Uptime:** `list_uptime_monitors`, `get_uptime_monitor`

Four tools write: `add_site`, `run_lighthouse`, `start_trace` and `start_lighthouse_run`. None changes or deletes anything on your website.

## Example questions

```
Search Console says example.com fails Core Web Vitals on mobile. How bad is it?
Which pages fail INP on mobile this week, and what do they share?
What should I fix first on my site?
Did yesterday's release make LCP slower?
```

## Registry listing

Published on the [Official MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.corewebvitals/coredash`. The manifest is [`server.json`](./server.json); a push that changes it publishes the new version through the workflow in `.github/workflows/publish-mcp.yml`. The same record is served as an MCP Server Card at https://www.coredash.app/.well-known/mcp/server-card.json.

## Related

- [`cwv-superpowers`](https://github.com/corewebvitals/cwv-superpowers): agent skills for Claude Code, Cursor and Gemini CLI that use this server to diagnose LCP, INP and CLS.

## License

MIT. See [LICENSE](./LICENSE).
