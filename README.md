# SideQuest World Events MCP Server

[![SideQuest World Events MCP connector](https://glama.ai/mcp/connectors/com.riahstudio.events/sidequest/badges/score.svg)](https://glama.ai/mcp/connectors/com.riahstudio.events/sidequest)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SideQuest%20World%20Events&connectorUrl=https%3A%2F%2Fevents.riahstudio.com%2Fmcp)

**Remote Streamable HTTP MCP server & REST API for upcoming public events across 5,800+ cities worldwide — refreshed hourly.**

- **Remote MCP Endpoint:** `https://events.riahstudio.com/mcp`
- **Official MCP Registry:** [`com.riahstudio.events/sidequest`](https://registry.modelcontextprotocol.io/v0/servers?search=riahstudio)
- **Glama Connector & Inspector:** [glama.ai/mcp/connectors/com.riahstudio.events/sidequest](https://glama.ai/mcp/connectors/com.riahstudio.events/sidequest)
- **REST API & OpenAPI 3.1:** [`https://events.riahstudio.com/v1`](https://events.riahstudio.com/v1) · [`openapi.json`](https://events.riahstudio.com/v1/openapi.json)
- **Docs & Free API Key:** [`https://events.riahstudio.com/agents`](https://events.riahstudio.com/agents) · [`llms.txt`](https://events.riahstudio.com/llms.txt)
- **Browse Live Cities:** [`https://events.riahstudio.com/world`](https://events.riahstudio.com/world)

No local install or sign-up required. Point any Streamable HTTP MCP client at `https://events.riahstudio.com/mcp`.

---

## Try It Online (Glama MCP Inspector)

You can browse all 9 tool schemas, inspect endpoint uptime and quality score, and test live queries directly in your browser on the [Glama SideQuest World Events connector page](https://glama.ai/mcp/connectors/com.riahstudio.events/sidequest).

---

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http sidequest-events https://events.riahstudio.com/mcp
```

### Claude Desktop, Cursor, VS Code, Windsurf, or Generic MCP Client
```json
{
  "mcpServers": {
    "sidequest-events": {
      "type": "http",
      "url": "https://events.riahstudio.com/mcp"
    }
  }
}
```

### Optional API Key Header
Everyday search and 25 smart checks/day work with **no key**. For higher rate limits (`300/min`, `10,000/day`) or prepaid smart-check credits, mint a free key at [`https://events.riahstudio.com/agents`](https://events.riahstudio.com/agents) and pass `X-API-Key`:

```json
{
  "mcpServers": {
    "sidequest-events": {
      "type": "http",
      "url": "https://events.riahstudio.com/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

### Install as an agent skill

```sh
npx skills add RiahStudio/sidequest-events-mcp --skill sidequest-events
```

Installs [`skills/sidequest-events/SKILL.md`](skills/sidequest-events/SKILL.md) so Claude Code, Codex, Cursor, Windsurf, and other `skills.sh`-compatible agents know how to query SideQuest via either MCP or the zero-signup REST API.

---

## Available MCP Tools (9)

| Tool | What it does |
| --- | --- |
| `find_events` | Search upcoming public events by city ID (`berlin-de`), place name (`Austin, TX`), or coordinates + radius, with time windows (`today`, `tonight`, `tomorrow`, `this_weekend`, `this_week`, `next_7_days`, or date range), topic, category, and free-only filters. |
| `find_cities` | Look up canonical city IDs, event counts, and time zones across 5,800+ cities. |
| `get_event` | Fetch full structured details for one event (venue, coordinates, wall-clock start/end, price, organizer, link, and source attribution). |
| `verify_event` | Live-check the organizer's page right now for cancellation, sold-out status, or updated ticket pricing before recommending an event. |
| `for_you` | Personalized event ranking using likes, dislikes, liked/hidden history, budget, time-of-day, and travel radius — nothing about the user is stored. |
| `start_huddle` | Start a private multi-agent group planning session so friends' agents can pick one event together. |
| `join_huddle` | Submit one person's private availability, tastes, budget, and max distance without revealing answers to other participants. |
| `huddle_status` | Read the shared shortlist of events that fit everyone in the group. |
| `huddle_vote` | Cast a participant's vote on candidate events until the group agrees. |

---

## Limits & Pricing

- **Everyday search is free:** `find_events`, `find_cities`, and `get_event` are free (`60/min` and `1,000/day` without a key; `300/min` and `10,000/day` with a free key).
- **Smart checks:** Every caller gets **25 free smart checks/day** across `for_you`, `verify_event`, and `start_huddle`. Past 25/day, calls draw from a prepaid Stripe credit jar (`$5` / `$20` / `$50`, never expires) at `$0.005` (`for_you`), `$0.01` (`verify_event`), and `$0.02` (`start_huddle`), or return HTTP `402 Payment Required`.
- **Organizers:** Promote an event in any city in the clearly labeled `meta.featured` slot (starting at `$15/week`) at [`https://events.riahstudio.com/feature`](https://events.riahstudio.com/feature).

---

## Attribution Rules

- Link each event to its organizer page (`url`) and credit its `source`.
- Send people to the organizer's page for tickets, schedule changes, and final confirmation.

Built by [Riah Studio](https://riahstudio.com). Contact: `sidequest@riahstudio.com`.
