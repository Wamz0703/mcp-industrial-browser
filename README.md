# mcp-industrial-browser

**An MCP server that lets AI agents read industrial documentation and turn it into
maintenance intelligence.** It browses technical manuals, datasheets and sensor
pages with Playwright, then returns structured diagnostics: fault signals,
severities, sensor readings, recommended actions and fleet-level risk rankings.

[![CI](https://github.com/JamieWamz/mcp-industrial-browser/actions/workflows/ci.yml/badge.svg)](https://github.com/JamieWamz/mcp-industrial-browser/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6)
![Playwright](https://img.shields.io/badge/Playwright-Chromium-2EAD33)
![MCP](https://img.shields.io/badge/MCP-stdio%20%7C%20Streamable%20HTTP-8A2BE2)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Why

Maintenance knowledge for pumps, compressors and conveyors is scattered across vendor
manuals, datasheets and monitoring dashboards. An LLM can't act on that unless
something fetches the pages, survives redirects and JavaScript, and pulls out the
numbers. This server does that work and hands the agent clean, structured data.

## Tools

| Tool | What it returns |
| --- | --- |
| `browse_page` | Compact page snapshot: final URL, HTTP status, headings, visible text, links, tables |
| `extract_diagnostics` | Maintenance signals with severity totals, numeric sensor readings, recommended actions and supporting evidence from prose and tables |
| `compare_diagnostics` | Baseline vs. current diff: new/resolved signals, severity changes, measurement deltas, revised actions |
| `list_page_links` | Deduplicated HTTP(S) crawl targets from manuals and vendor docs |
| `crawl_pages` | Bounded multi-page crawl with depth, same-origin and regex filters |
| `inspect_fleet` | Inspects up to 20 assets concurrently, ranks maintenance risk, tolerates individual failures, aggregates fleet-wide signals |

Fleet risk scoring is an explainable heuristic, not a safety certification: each
unique informational, warning and critical signal adds 2, 12 and 30 points (capped
at 100), and any critical signal makes the asset critical.

## Engineering highlights

- **Two transports.** stdio for local MCP clients, and stateless Streamable HTTP
  (`/mcp`) for remote deployment, with `/health` and a discovery page at `/`.
- **Secure by default.** Bearer-token auth is mandatory in production. The docs
  cover egress controls against SSRF to private services and cloud metadata.
- **Fast and isolated.** A fresh browser context per request. Images, media and
  fonts are blocked to speed up text extraction.
- **Deployable anywhere.** The Docker image bundles Chromium and its system
  dependencies, so it runs on Render, Railway, Fly.io, Cloud Run or a VPS.
- **Tested.** Suites cover extraction, browser snapshots, bounded crawling,
  redirects, fleet inspection and the HTTP auth boundary.

## Quick start

```bash
git clone https://github.com/JamieWamz/mcp-industrial-browser.git
cd mcp-industrial-browser
npm install && npx playwright install chromium && npm run build
```

Register it with a local MCP client (Claude Desktop, Cursor, etc.):

```json
{
  "mcpServers": {
    "industrial-browser": {
      "command": "node",
      "args": ["/absolute/path/to/mcp-industrial-browser/dist/index.js"]
    }
  }
}
```

### Run as a remote server

```bash
MCP_AUTH_TOKEN="a-long-random-secret" npm run start:http   # PORT defaults to 3000
curl http://localhost:3000/health
```

Connect remote clients to `https://your-host/mcp` with
`Authorization: Bearer <token>`. With Docker:

```bash
docker build -t mcp-industrial-browser .
docker run --rm -p 3000:3000 -e MCP_AUTH_TOKEN="a-long-random-secret" mcp-industrial-browser
```

Only give tokens to trusted clients. The server fetches arbitrary URLs, so
block private networks and metadata endpoints at the network level when it is
internet-facing.

## Example inputs

```jsonc
// crawl_pages: follow the troubleshooting section of a manual
{ "startUrl": "https://example.com/manual/", "maxPages": 8, "maxDepth": 2,
  "sameOrigin": true, "linkPattern": "maintenance|troubleshooting|alarm" }

// compare_diagnostics: what changed on pump 7?
{ "baselineUrl": "https://example.com/pump-7/baseline",
  "currentUrl":  "https://example.com/pump-7/current" }

// inspect_fleet: rank three assets by risk
{ "assets": [
    { "name": "Pump A", "url": "https://example.com/assets/pump-a" },
    { "name": "Pump B", "url": "https://example.com/assets/pump-b" },
    { "name": "Compressor 3", "url": "https://example.com/assets/compressor-3" } ],
  "concurrency": 3 }
```

## Development

```bash
npm run verify                          # typecheck + tests + build
npm run dev                             # stdio, live reload
MCP_AUTH_TOKEN=dev-secret npm run dev:http
```

## Author

Built by **Mundia Wamuyuwa**, a software engineer in Kitwe, Zambia, focused on
AI agent tooling and industrial automation. Available for custom MCP servers,
browser automation and data-extraction pipelines.
Contact: [wamuyuwamundia@gmail.com](mailto:wamuyuwamundia@gmail.com)

## License

MIT. Copyright 2026 Mundia Wamuyuwa.
