# MCP Servers

MCP (Model Context Protocol) servers give the agent extra tools — browser control, web search,
live library docs, deployment management, UI components. The kit ships with these configured in
`.mcp.json` (Claude Code) and `.codex/config.toml` (Codex/OpenCode).

> Rule 1 (docs before code) leans on **Context7** + **Tavily** — query them before using any
> library API. Never improvise from possibly-stale memory.

## At a glance

| Server | What it does | Transport | API key |
|---|---|---|---|
| `chrome-devtools` | Drive + inspect a live Chrome (screenshots, network, console, perf traces) | stdio `npx` | none |
| `playwright` | Browser automation / E2E testing | stdio `npx` | none |
| `shadcn` | Add shadcn/ui components from the agent | stdio `npx` | none |
| `context7` | Pull **up-to-date library docs** into the prompt (kills hallucinated APIs) | stdio `npx` | optional (free, rate-limited) |
| `tavily` | **Real-time web search** + extract / map / crawl | stdio `npx` | **required** |
| `vercel` | Manage Vercel projects, deployments, logs; search Vercel docs | remote (OAuth) | OAuth (browser) |

## Install commands (all run via `npx`, no global install needed)

| Server | Command |
|---|---|
| chrome-devtools | `npx -y chrome-devtools-mcp@latest` |
| playwright | `npx -y @playwright/mcp@latest` |
| shadcn | `npx -y shadcn@latest mcp` |
| context7 | `npx -y @upstash/context7-mcp@latest` |
| tavily | `npx -y tavily-mcp@latest` (needs `TAVILY_API_KEY`) |
| vercel | `npx -y mcp-remote https://mcp.vercel.com` (OAuth on first use) |

## API keys

- **Tavily** — get a key at <https://www.tavily.com/> (free tier available). Set it as the
  `TAVILY_API_KEY` env var in `.mcp.json` (under the `tavily` server's `env`) and in
  `.codex/config.toml` (under `[mcp_servers.tavily.env]`). Replace `<your-tavily-api-key>`.
- **Context7** — optional. Get a free key at <https://context7.com/dashboard> for higher rate
  limits. Without a key it still works (just lower limits). See Context7's manual setup for
  passing the key via the `CONTEXT7_API_KEY` header on the remote URL `https://mcp.context7.com/mcp`.
- **Vercel** — no key. On first use, `mcp-remote` opens a browser for OAuth. Run `/mcp` in
  Claude Code (or the equivalent in your client) to complete authorization.
- **chrome-devtools / playwright / shadcn** — no key needed.

## Per-server notes

### chrome-devtools (Google Chrome DevTools)
Official Chrome DevTools MCP. Drives a real Chrome via Puppeteer: navigate, click, fill,
take screenshots, read console + network, record performance traces, run Lighthouse audits.
Configured with `--no-usage-statistics` to opt out of Google usage-data collection (remove the
flag to allow it). Officially supports Google Chrome / Chrome for Testing only.
Source: <https://github.com/ChromeDevTools/chrome-devtools-mcp>

### playwright
Browser automation and E2E test driving via Playwright. Use for live UI testing (rule: keep
ONE browser session across steps — don't spin up a context per action).
Source: <https://github.com/microsoft/playwright-mcp>

### shadcn
The shadcn/ui CLI as an MCP server. Lets the agent add and compose shadcn components directly.
Source: <https://ui.shadcn.com/docs/mcp>

### context7
Pulls version-specific, up-to-date documentation and code examples for any library straight
into the prompt — the first line of defense against hallucinated / outdated APIs (rule 1).
Tip: pin a library by adding its Context7 ID to the prompt (e.g. `use library /vercel/next.js`).
Source: <https://github.com/upstash/context7>

### tavily
Real-time web search, page extraction, site mapping, and crawling. The fallback after
Context7 for current best practice / unknown errors (rule 15). Supports `DEFAULT_PARAMETERS`
env for default search options.
Source: <https://github.com/tavily-ai/tavily-mcp>

### vercel
Vercel's official remote MCP (OAuth). Search Vercel docs, manage projects + deployments,
analyze deployment logs. Remote-only — bridged to stdio via `mcp-remote`.
Source: <https://vercel.com/docs/agent-resources/vercel-mcp>

## Enable / disable a server

Comment out or delete its block in `.mcp.json` and `.codex/config.toml`, then restart the agent.
To add a new one, follow the same `command` / `args` (stdio) or `mcp-remote <url>` (remote) shape.
