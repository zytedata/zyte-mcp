# Zyte MCP Server

**Zyte MCP is the official, hosted Model Context Protocol (MCP) server from Zyte. It gives AI agents web scraping, browser rendering, AI data extraction and web search through Zyte API, plus control of Scrapy Cloud and Zyte Agent, at one URL: `https://mcp.zyte.com/v1/mcp`.**

It works with Claude Code, claude.ai, ChatGPT, Codex CLI, GitHub Copilot, VS Code and any MCP client that supports remote servers with OAuth.

[![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0.1%2Fservers%2Fcom.zyte%252Fmcp%2Fversions%2Flatest&query=%24.server.version&label=MCP%20Registry&logo=modelcontextprotocol)](https://registry.modelcontextprotocol.io/v0.1/servers/com.zyte%2Fmcp/versions/latest)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=zyte&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.zyte.com%2Fv1%2Fmcp%22%7D)

[Quick start](#quick-start) · [Set up your client](#set-up-your-client) · [Tools](#tools) · [Which tool to use](#which-tool-to-use) · [Pricing](#pricing-and-free-trial) · [Troubleshooting](#troubleshooting) · [FAQ](#faq) · [Videos](#videos) · [Docs](https://docs.zyte.com/zyte-web-data/mcp.html)

**Free to connect.** New Zyte accounts get $5 of Zyte API trial credit for their first month, and no credit card is needed to start ([pricing](https://www.zyte.com/pricing/)).

> **What this repository is.** Setup guides, client configs, example prompts and the MCP registry manifest for Zyte MCP. The server is hosted and run by Zyte and is not open source, so there is nothing to install or self-host. For help with the service, contact [Zyte support](https://support.zyte.com/support/tickets/new).

[![Video: Your AI agent deserves better web access (5 minutes). Claude's WebFetch and Zyte MCP fetch the same page, then a tour of the Zyte MCP tools.](https://img.youtube.com/vi/wbaVOWvCUgc/maxresdefault.jpg)](https://www.youtube.com/watch?v=wbaVOWvCUgc)

*[Your AI agent deserves better web access](https://www.youtube.com/watch?v=wbaVOWvCUgc) (5 min): Claude's WebFetch and Zyte MCP on the same page, then extraction, browser tools, usage stats and Scrapy Cloud.*

---

## Overview

Zyte MCP connects your AI agent to the infrastructure Zyte customers use to collect web data at scale. You ask in plain words, your agent calls Zyte API, Scrapy Cloud or Zyte Agent through Zyte MCP, and the result comes back in the chat.

- **73 tools in three groups** (December 2026): 11 for Zyte API and your account, 33 for Scrapy Cloud, 29 for Zyte Agent. See [Tools](#tools).
- **Read pages your agent's own browsing can't.** Zyte API handles bans, proxies, retries and JavaScript rendering, so your agent can fetch, render and screenshot pages that block plain HTTP clients.
- **Clean Markdown for LLMs.** In Zyte's internal benchmark of 35 HTML-cleanup tools and three hosted services across 299 real pages, Zyte's Markdown kept 95% of the main content, removed 85% of page chrome and cut HTML token volume by about 97% ([source](https://www.zyte.com/blog/introducing-zyte-mcp/)).
- **Structured data without selectors.** AI extraction returns products, articles, job postings, listing items and links to follow, or any custom fields you describe in plain words.
- **Web search** with structured results, by country and language.
- **Run your scraping stack from chat.** Start, schedule and debug Scrapy Cloud jobs, read logs and items, and deploy code.
- **Build and maintain spiders with [Zyte Agent](https://github.com/zytedata/zyte-agent).** Describe the data you need, and the agent builds a Scrapy spider, deploys it, monitors its runs and prepares tested fixes when a website changes.
- **OAuth sign-in, no API key in your config.** Your client gets a short-lived, scoped token instead of a permanent key ([source](https://www.zyte.com/blog/introducing-zyte-mcp/)).

---

## Quick start

1. **Add the server** to your client with the URL `https://mcp.zyte.com/v1/mcp` (Streamable HTTP). In Claude Code:

   ```shell
   claude mcp add --transport http zyte https://mcp.zyte.com/v1/mcp
   claude mcp login zyte
   ```

   Other clients are below in [Set up your client](#set-up-your-client).

2. **Sign in to Zyte** in the browser window that opens. No account yet? You can [sign up](https://app.zyte.com/account/signup/zyteapi) during sign-in and get $5 in trial credit.

3. **Check that it works.** Ask your agent:

   ```text
   Fetch https://example.com with Zyte and tell me the title of the page.
   ```

   You should get *Example Domain*, and see a `fetch_http` tool call. The request shows up in your Zyte API stats under the key `mcp_access_key`.

---

## Set up your client

Every client uses the same URL, `https://mcp.zyte.com/v1/mcp`, and signs in through your browser (OAuth). Ready-made config files are in [`examples/clients/`](examples/clients/README.md).

### Claude Code

```shell
claude mcp add --transport http zyte https://mcp.zyte.com/v1/mcp
claude mcp login zyte
```

You can also run `/mcp` inside Claude Code and sign in to Zyte from there.

### claude.ai and Claude desktop app

1. Open **Settings**, then **Connectors**.
2. Select **Add custom connector**.
3. Set the name to `Zyte` and the URL to `https://mcp.zyte.com/v1/mcp`, and add it.
4. Select **Connect**, and sign in to Zyte.

On Team and Enterprise plans, an Owner adds the connector once, and then each member selects **Connect**.

### ChatGPT

1. Open **Settings**, then **Apps**, then **Advanced settings**, and turn on **Developer mode**.
2. Back in **Apps**, select **Create**.
3. Set the name to `Zyte`, the MCP server URL to `https://mcp.zyte.com/v1/mcp` and authentication to **OAuth**, then create it.
4. Sign in to Zyte when prompted, then pick Zyte from the tools menu in a chat.

On Business and Enterprise workspaces, an admin may need to allow Developer mode first.

### VS Code (GitHub Copilot)

Use the **Install in VS Code** badge above, or run:

```shell
# macOS, Linux
code --add-mcp '{"name":"zyte","type":"http","url":"https://mcp.zyte.com/v1/mcp"}'
```

```powershell
# Windows
code --add-mcp '{\"name\":\"zyte\",\"type\":\"http\",\"url\":\"https://mcp.zyte.com/v1/mcp\"}'
```

Then start the server from the **MCP Servers** view and sign in to Zyte when prompted.

### Codex CLI

```shell
codex mcp add zyte --url https://mcp.zyte.com/v1/mcp
codex mcp login zyte
```

### GitHub Copilot CLI

```shell
copilot mcp add --transport http zyte https://mcp.zyte.com/v1/mcp
copilot mcp login zyte
```

### Any other MCP client

```json
{
  "mcpServers": {
    "zyte": {
      "type": "http",
      "url": "https://mcp.zyte.com/v1/mcp"
    }
  }
}
```

Then follow your client's instructions to sign in to the server.

### Install as a plugin (with Zyte skills)

The **Agentic Web Data** plugin bundles Zyte MCP with Zyte's web scraping skills ([docs](https://docs.zyte.com/zyte-web-data/install.html)):

```shell
# Claude Code
claude plugin marketplace add zytedata/claude-skills
claude plugin install zyte-web-data@zyte-ai

# Codex CLI
codex plugin marketplace add zytedata/codex-skills
codex plugin add zyte-web-data@zyte-ai

# Copilot CLI
copilot plugin marketplace add zytedata/copilot-skills
copilot plugin install zyte-web-data@zyte-ai

# Any other agent that reads agent skills
npx skills add zytedata/skills
```

If you install the plugin, don't also add the server with `claude mcp add`, or every tool is listed twice.

---

## Tools

Zyte MCP has 73 tools (December 2026). The [docs](https://docs.zyte.com/zyte-web-data/mcp.html#tools) have the current list.

### Zyte API and account (11 tools)

| Tool | What it does |
|---|---|
| `fetch_http` | Get a URL with a plain HTTP `GET`, `HEAD` or `OPTIONS` request while avoiding bans. Best for static pages and APIs. Read-only. |
| `send_http_request` | Like `fetch_http`, with any method and body: forms, GraphQL, API calls that may change data. |
| `fetch_page` | Open a URL in a browser and return rendered HTML, a screenshot or both. Can scroll, wait and navigate. Read-only. |
| `fetch_page_interactive` | Like `fetch_page`, after clicking, typing, selecting or running JavaScript. |
| `extract_from_http` | AI extraction from a page downloaded over HTTP: product, article, job posting, listing items, links to follow, or custom fields in plain words. |
| `extract_from_browser` | AI extraction from a browser-rendered page. |
| `extract_from_browser_interactive` | AI extraction after interacting with the page. |
| `search` | Web search with structured results, with optional country and language. |
| `zyte_api_domain_pricing` | Check whether Zyte API supports a website and what a request to it costs. |
| `zyte_api_usage_stats` | Your Zyte API usage: requests, cost, response times and status codes, in total or by date, domain or feature. |
| `user_info` | List the Zyte organizations you belong to. |

All fetch and extract tools accept location and IP type, cookies and sessions.

### Scrapy Cloud (33 tools)

| Area | Tools |
|---|---|
| Projects | `scrapy_cloud_list_projects`, `scrapy_cloud_get_project`, `scrapy_cloud_get_project_activity`, `scrapy_cloud_create_project` |
| Spiders and scripts | `scrapy_cloud_list_spiders`, `scrapy_cloud_run_spider`, `scrapy_cloud_run_script` |
| Jobs | `scrapy_cloud_list_jobs`, `scrapy_cloud_get_job`, `scrapy_cloud_cancel_job`, `scrapy_cloud_update_job_tags` |
| Job data | `scrapy_cloud_get_job_log`, `scrapy_cloud_get_job_requests`, `scrapy_cloud_get_job_items`, `scrapy_cloud_get_job_item_stats` |
| Schedules | `scrapy_cloud_list_periodic_jobs`, `scrapy_cloud_get_periodic_job`, `scrapy_cloud_create_periodic_job`, `scrapy_cloud_update_periodic_job`, `scrapy_cloud_delete_periodic_job` |
| Settings | `scrapy_cloud_get_project_settings`, `scrapy_cloud_update_project_settings`, `scrapy_cloud_get_spider_settings`, `scrapy_cloud_update_spider_settings` |
| Code and deploys | `scrapy_cloud_get_project_repository`, `scrapy_cloud_create_project_repository`, `scrapy_cloud_deploy_project_repository`, `scrapy_cloud_get_deployment` |
| Collections | `scrapy_cloud_list_collections`, `scrapy_cloud_get_collection_records`, `scrapy_cloud_put_collection_record`, `scrapy_cloud_delete_collection_records`, `scrapy_cloud_delete_collection` |

### Zyte Agent (29 tools)

| Area | Tools |
|---|---|
| Explore a website | `project_exploration_start` |
| Build and change spiders | `project_change_start`, `project_change_decide`, `project_change_cancel`, `change_deploy` |
| Talk to the agent | `agent_list`, `agent_updates`, `agent_send`, `pending_decisions` |
| Monitoring setup | `monitoring_setup_start`, `monitoring_rules_view`, `monitoring_rule_change`, `monitoring_state`, `monitoring_inventory`, `monitoring_notifications` |
| Spider health | `spider_list`, `spider_health`, `run_verdict` |
| Issues | `monitoring_alerts`, `monitoring_alert_heal`, `monitoring_alert_resolve`, `monitoring_alert_snooze`, `monitoring_duplicates` |
| Fixes | `heal_view`, `heal_questions`, `heal_question_answer`, `spider_notes` |
| Self-healing settings | `project_healing`, `monitoring_heal_policy` |

More on Zyte Agent: [zytedata/zyte-agent](https://github.com/zytedata/zyte-agent).

---

## Which tool to use

Your agent picks tools by itself. If you want to steer it, or you're writing instructions for it:

- **You know the URL and the page is static:** `fetch_http`. It's the fastest and cheapest, usually under a second.
- **The page needs JavaScript, or you need a screenshot:** `fetch_page`.
- **You need to click, type, scroll or accept a cookie banner first:** `fetch_page_interactive`.
- **You want fields, not HTML** (price, title, author, a list of items): `extract_from_http`, or `extract_from_browser` if the page needs JavaScript.
- **You don't have a URL yet:** `search`.
- **You want to know if a site is supported and what it costs before you start:** `zyte_api_domain_pricing`.
- **You need the same data every day or week:** don't loop fetch calls. Ask [Zyte Agent](https://github.com/zytedata/zyte-agent) to build a spider and schedule it.
- **A Scrapy Cloud job failed:** `scrapy_cloud_get_job`, then `scrapy_cloud_get_job_log`.

| Tool | Best for | Returns |
|---|---|---|
| `fetch_http` | Static pages, APIs | Page content, status, headers |
| `fetch_page` | JavaScript pages, screenshots | Rendered HTML, screenshot |
| `extract_from_http` / `extract_from_browser` | Products, articles, jobs, listings, custom fields | Structured JSON |
| `search` | Finding sources | Structured search results |
| `scrapy_cloud_*` | Running and debugging spiders | Jobs, logs, items, schedules |
| Zyte Agent tools | Building and maintaining spiders | Spiders, samples, fixes |

---

## Example prompts

Copy any of these into your agent. Name Zyte in the prompt so the agent uses Zyte MCP rather than its own browsing.

**Read and extract**

```text
Fetch https://books.toscrape.com with Zyte and tell me the page title.
Open this page in a browser with Zyte, accept the cookie banner and take a screenshot.
Extract the name, price, currency, availability and SKU from this product URL. Return JSON and flag any field that is missing from the page.
```

**Research**

```text
Search the web with Zyte for "zyte api pricing" as seen from Germany.
Search for the latest official sources about [topic]. Fetch the five best pages, including any ordinary browsing cannot read, and cite a URL for every claim.
```

**Plan and cost**

```text
Does Zyte API support example.com, and how much does a request to it cost?
How much did I spend on Zyte API this week, by domain?
```

**Scrapy Cloud**

```text
Why did the last job of my books spider fail?
Find the latest incomplete run for this spider. Compare it with the previous successful job, inspect the errors and show three affected item samples.
Run my books spider every Monday at 09:00 UTC.
```

**Zyte Agent**

```text
Build a spider for the books on https://books.toscrape.com.
Set up monitoring and self-healing for my books spider. Ask me to review fixes before they are deployed.
```

More prompts, grouped by job: [`examples/prompts.md`](examples/prompts.md).

---

## Use cases

### Ground AI research in the live web
Give your agent search plus pages it can read, including ones that block ordinary browsing, and ask it to cite a URL for every claim.

### Product and price data
Extract name, price, currency, availability and SKU from product pages as JSON, without writing selectors. For a recurring feed, hand it to Zyte Agent. Walkthrough: [Competitor price monitoring for Black Friday and Cyber Monday with Zyte's MCP in Claude](https://www.zyte.com/blog/competitor-price-monitoring-claude-zyte-mcp/).

### Content for RAG and LLM pipelines
Turn pages into clean Markdown for chunking and embedding while you explore sources; for the production pipeline, call Zyte API from code. Walkthrough: [Web scraping for RAG: build a reliable pipeline with Zyte API, Qdrant and LangChain](https://www.zyte.com/blog/uninterrupted-web-data-for-rag-pipelines/).

### Plan a scraper before you write it
Check what a site returns, whether it needs a browser and what it costs, before you commit to a build. Walkthrough: [How I use Zyte MCP to plan web scrapers](https://www.zyte.com/blog/zyte-mcp-plan-web-scrapers/). Video: [Use AI to plan a more reliable web scrape](https://www.youtube.com/watch?v=0l2LBOBqk5s) (9 min).

### Operate Scrapy Cloud from chat
Diagnose failed jobs, compare runs, tag jobs, change settings and schedules, and check spend.

### Build and maintain spiders with an agent
Describe the data; Zyte Agent explores the site, shows a sample, builds a Scrapy spider, deploys it, monitors every run and prepares tested fixes. See [zytedata/zyte-agent](https://github.com/zytedata/zyte-agent).

**When not to use Zyte MCP:** large recurring crawls (use a scheduled spider instead of thousands of tool calls), and pages your agent already reads fine on its own ([source](https://www.zyte.com/blog/12-things-to-use-zyte-mcp-for/)).

---

## Pricing and free trial

| | |
|---|---|
| Connecting Zyte MCP | Free. There is no separate MCP fee. |
| What your agent does through it | Billed to your Zyte account at [Zyte API](https://www.zyte.com/pricing/), Scrapy Cloud and [Zyte Agent](https://docs.zyte.com/zyte-agent/pricing.html) prices. |
| Free trial | $5 of Zyte API credit for your first month. No credit card needed to start. |
| Zyte API, pay as you go | HTTP requests $0.13 to $1.27 per 1,000; browser requests $1.01 to $16.08 per 1,000, depending on how hard the site is. Only successful responses are billed. From $0.06 per 1,000 on commitment plans. |
| Search and browser actions | Search $0.85 per 1,000 result pages. Browser actions (clicking, typing, scrolling) are an add-on: $2.21 to $17.28 per 1,000 requests including rendering. Some advanced features, such as AI extraction, can cost extra. |
| Scrapy Cloud | Starter plan free. Professional $9 per unit per month. Scheduled runs need a paid unit. |
| Zyte Agent | Priced by AI work. Typical estimates: explore about $0.15, build about $0.50, repair about $0.30, plus Zyte API requests. |

Prices as listed on [zyte.com/pricing](https://www.zyte.com/pricing/) and [docs.zyte.com](https://docs.zyte.com/zyte-agent/pricing.html) in December 2026. Check those pages for current prices.

**Cap your spend.** Your agent's Zyte API requests use a dedicated API key of your organization, named `mcp_access_key`. Set a spending limit on that key in the Zyte dashboard and filter your usage stats by it. The cap doesn't cover Scrapy Cloud jobs your agent starts, or work handed to Zyte Agent: Zyte Agent's own Zyte API requests use your organization's oldest active API key, and its AI work counts toward your subscription spending limit.

One prompt can turn into many billed requests, because your agent decides how many tools to call. Ask it to estimate first with `zyte_api_domain_pricing`.

---

## Limits

- **Rate limits:** Zyte MCP traffic counts toward your Zyte API rate limits: 3,000 requests per minute per API key on standard plans, custom on Enterprise ([docs](https://docs.zyte.com/zyte-api/usage/rate-limit.html)). Responses with status 429 or 503 are not charged.
- `zyte_api_usage_stats` is limited to 20 requests per minute.
- **Speed:** plain HTTP requests usually take under a second; browser rendering and search take several seconds.
- **Organizations:** only organizations with an active Zyte API or Scrapy Cloud plan are offered. If you belong to several, your agent asks which to use. To stop it asking, add a line like this to `AGENTS.md` or `CLAUDE.md`:

  ```text
  Use the Zyte organization with ID 123456.
  ```

  Your organization ID is the number in `https://app.zyte.com/o/<ID>`.
- **Zyte Agent** works with publicly accessible websites only and can't log in to a website.

---

## Security and permissions

- **Sign-in:** OAuth, in your browser. Your client gets a short-lived, scoped token, and no permanent Zyte API key goes into your agent's configuration.
- **What your agent can change:** it can start and cancel jobs, change and delete schedules, change settings, write and delete collection records, deploy code, and change monitoring. **Deleting a schedule, a collection or records cannot be undone.** Your agent is told to confirm with you before any change, and to ask you before Zyte Agent code is merged or deployed (unless you turn on automatic merging). Review tool calls before you approve them.
- **Data:** prompts and page content handled by Zyte Agent can be sent to third-party AI model providers. Don't put API keys or passwords in prompts. Zyte Agent doesn't use your spiders, data or fixes to train models.


---

## Troubleshooting

### My agent doesn't use Zyte
Name Zyte in the prompt, for example "Fetch this page with Zyte". If you have other web tools installed, your agent may prefer them.

### `401 Unauthorized` or "Invalid Zyte API credential"
Your sign-in was not accepted. Sign in again: `claude mcp login zyte`, `codex mcp login zyte`, or reconnect the connector in your client.

### "Choose an organization"
You belong to more than one Zyte organization. Tell your agent which one to use, or pin it in `AGENTS.md` or `CLAUDE.md` (see [Limits](#limits)).

### My organization isn't offered when I sign in
Only organizations with an active Zyte API or Scrapy Cloud plan are offered.

### My agent can't use Zyte Agent
On accounts created before 9 December 2026, an organization owner has to activate Zyte Agent in the Zyte dashboard first. Zyte Agent also needs a Zyte API subscription, and pauses when your trial ends or you reach your spending limit.

### "Not found" or "invalid argument"
The project, job or spider ID doesn't exist, or you don't have access to it. Ask your agent to list projects or jobs first, then retry.

### `429` or `503` (rate limited)
These responses aren't charged. Wait and retry, or ask your agent to make fewer requests in parallel.

### Slow responses or timeouts
Browser rendering and search take several seconds per request. Use `fetch_http` when the page doesn't need JavaScript.

### Every tool is listed twice
You added the server with `claude mcp add` and also installed the Agentic Web Data plugin. Remove one.

### More requests than I expected
Your agent decides how many tools to call. Check usage by domain with `zyte_api_usage_stats`, and set a spending limit on `mcp_access_key`.

Still stuck? [Open a support ticket](https://support.zyte.com/support/tickets/new) with the tool name, the error, the time in UTC, your organization ID and the `request_id` if you have one,.

---

## FAQ

**What is Zyte MCP?**
Zyte MCP is Zyte's official hosted MCP server. It lets AI agents such as Claude, ChatGPT and Copilot fetch and render web pages, extract structured data, search the web, run Scrapy Cloud jobs and work with Zyte Agent, through one URL: `https://mcp.zyte.com/v1/mcp`.

**Is Zyte MCP free?**
Connecting is free. What your agent does through it is billed at Zyte API, Scrapy Cloud and Zyte Agent prices. New accounts get $5 of trial credit for their first month.

**Is Zyte MCP open source? Can I self-host it?**
No. The server is hosted by Zyte. This repository holds docs, configs and examples. To call Zyte API from your own code, use the [Zyte API](https://docs.zyte.com/zyte-api/get-started.html) directly.

**Do I need an API key?**
No. You sign in with your Zyte account in the browser (OAuth). Your agent's requests use a dedicated key, `mcp_access_key`, so you can track and cap them.

**Can Claude or ChatGPT scrape websites with Zyte MCP?**
Yes. Add Zyte MCP as a connector in claude.ai or as an app in ChatGPT (Developer mode), sign in, and ask in plain words, for example "Extract the price and availability from this product page with Zyte".

**Does it handle JavaScript-heavy pages and bans?**
Yes. `fetch_page` and `extract_from_browser` render pages in a browser, and Zyte API handles proxies, retries and bans for every request.

**Can it return Markdown?**
Yes. Zyte MCP can return clean Markdown for LLMs ([source](https://www.zyte.com/blog/train-ai-on-industry-leading-markdown-with-zytes-new-extraction-mode/)).

**How is Zyte MCP different from Zyte API?**
Zyte API is the HTTP API you call from code. Zyte MCP exposes Zyte API, Scrapy Cloud and Zyte Agent as tools an AI agent can call on its own.

**How is Zyte MCP different from Zyte Agent?**
Zyte MCP is the connection. Zyte Agent is a hosted agent, reachable through Zyte MCP or the Zyte dashboard, that builds, deploys, monitors and repairs Scrapy spiders.

**How is it different from the Agentic Web Data plugin?**
The plugin bundles Zyte MCP with skills that teach your coding agent Zyte's web scraping practices. Install the plugin if you want both, or add Zyte MCP alone.

**How is it different from Scrapy MCP?**
[Scrapy MCP](https://www.zyte.com/blog/announcing-scrapy-mcp/) is a separate MCP server for inspecting Scrapy crawls live. Zyte MCP is the hosted server for Zyte's products.

**Which clients are supported?**
Any MCP client that supports remote Streamable HTTP servers with OAuth. Zyte documents Claude Code, claude.ai, ChatGPT, Codex CLI, GitHub Copilot CLI and VS Code.

**Can my agent delete things?**
Yes, some tools can delete schedules, collections and records, and those deletions can't be undone. Your agent is told to confirm before any change. Review tool calls before approving them.

**Can I limit how much my agent spends?**
Yes. Set a spending limit on the `mcp_access_key` API key in the Zyte dashboard.

---

## Videos

| Video | Length | What it shows |
|---|---|---|
| [Your AI agent deserves better web access](https://www.youtube.com/watch?v=wbaVOWvCUgc) | 5 min | Claude's WebFetch and Zyte MCP on the same page, then a tour of the tools |
| [Use AI to plan a more reliable web scrape](https://www.youtube.com/watch?v=0l2LBOBqk5s) | 9 min | Claude and Zyte MCP work out how to crawl a website and check the route returns all the data |
| [Getting started with Zyte Agent](https://www.youtube.com/watch?v=E66tFdcae_4) | 4 min | Building, deploying and repairing a Scrapy spider with Zyte Agent |

More on the [Zyte YouTube channel](https://www.youtube.com/@zytedata).

---

## Documentation and links

| Resource | Link |
|---|---|
| Zyte MCP docs | https://docs.zyte.com/zyte-web-data/mcp.html ([Markdown](https://docs.zyte.com/zyte-web-data/mcp.md)) |
| Product page | https://www.zyte.com/mcp/ |
| MCP Registry entry | [`com.zyte/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers/com.zyte%2Fmcp/versions/latest) |
| Zyte Agent | https://github.com/zytedata/zyte-agent |
| Agentic Web Data plugin | https://docs.zyte.com/zyte-web-data/install.html |
| Zyte API pricing | https://www.zyte.com/pricing/ |
| Launch post | [Introducing Zyte MCP](https://www.zyte.com/blog/introducing-zyte-mcp/) (30 Sep 2026) |
| 12 things to use it for | [12 things I use Zyte MCP for, ranked](https://www.zyte.com/blog/12-things-to-use-zyte-mcp-for/) |
| Videos | [Your AI agent deserves better web access](https://www.youtube.com/watch?v=wbaVOWvCUgc) · [more](#videos) |
| For AI agents | [`llms.txt`](llms.txt), [`AGENTS.md`](AGENTS.md) |

---

## Changelog

Last updated: 17 December 2026. Full history: [CHANGELOG.md](CHANGELOG.md).

- **December 2026:** 29 Zyte Agent tools added (Zyte Agent launch). 73 tools in total.
- **October to December 2026:** 3 Zyte API tools (`send_http_request`, `fetch_page_interactive`, `extract_from_browser_interactive`) and 7 Scrapy Cloud tools added.
- **November 2026:** Listed in the official MCP Registry as `com.zyte/mcp`.
- **30 September 2026:** Zyte MCP launched with 34 tools for Zyte API and Scrapy Cloud.

---

## Support

- Product help: [Zyte support](https://support.zyte.com/support/tickets/new)
- Community: [Zyte forum](https://forum.zyte.com/) and [Discord](https://discord.com/invite/DwTnbrm83s)

## License

The contents of this repository (docs, configs and examples) are released under the [Apache License 2.0](LICENSE). The Zyte MCP service is governed by [Zyte's terms](https://www.zyte.com/terms-policies/).
