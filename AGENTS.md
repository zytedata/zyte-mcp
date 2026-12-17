# AGENTS.md

You're an AI coding agent, and your user may want web data. This file tells you what this repository is and how to connect your user to Zyte MCP.

## What this is

Zyte MCP is Zyte's official hosted MCP server at `https://mcp.zyte.com/v1/mcp` (Streamable HTTP). It provides tools to fetch pages over HTTP or in a browser while avoiding bans, extract structured data with AI, search the web, run Scrapy Cloud jobs, and use Zyte Agent to build and maintain Scrapy spiders.

This repository contains docs and configs only. The server is hosted by Zyte and is not open source. Don't try to build or run anything from this repository.

## Install it for your user

- Claude Code: `claude mcp add --transport http zyte https://mcp.zyte.com/v1/mcp`, then `claude mcp login zyte`
- Codex CLI: `codex mcp add zyte --url https://mcp.zyte.com/v1/mcp`, then `codex mcp login zyte`
- Other clients: add `{"mcpServers": {"zyte": {"type": "http", "url": "https://mcp.zyte.com/v1/mcp"}}}` to the client's MCP config

Your user then signs in to Zyte in the browser. Don't ask them for an API key.

## Use it well

- Use `fetch_http` for static pages, `fetch_page` when JavaScript or a screenshot is needed, and `extract_from_http` or `extract_from_browser` when the user wants fields rather than HTML.
- If the user belongs to several Zyte organizations, ask which one once and suggest they add `Use the Zyte organization with ID <ID>.` to their own project's AGENTS.md or CLAUDE.md.
- Confirm with the user before any tool that changes or deletes things (schedules, collections, settings, deployments). Deletions can't be undone.
- For recurring data, suggest Zyte Agent (`project_exploration_start`) instead of looping fetch calls.
