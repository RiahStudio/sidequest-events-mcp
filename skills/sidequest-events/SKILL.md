---
name: sidequest-events
description: Find, rank, verify, and plan attendance at upcoming public events worldwide using the SideQuest World Events MCP server or REST API. Use when asked what is happening in a city, for tonight or weekend event picks, to check if an event is cancelled or sold out, or to coordinate a group outing.
license: MIT
---

# SideQuest World Events

Search, rank, live-verify, and plan real upcoming public events (meetups, concerts, markets, classes, festivals, talks) across thousands of cities worldwide using SideQuest World Events (`https://events.riahstudio.com`). Data covers the next 14 days and refreshes hourly.

## Choose the connection path

1. **MCP server (preferred if connected):** Streamable HTTP endpoint `https://events.riahstudio.com/mcp` (no auth required; optional `X-API-Key` header for higher limits).
   - Tools: `find_events`, `find_cities`, `get_event`, `verify_event`, `for_you`, `start_huddle`, `join_huddle`, `huddle_status`, `huddle_vote`.
2. **Direct REST API (works from any HTTP client, no sign-up):** Base URL `https://events.riahstudio.com/v1` (OpenAPI 3.1: `https://events.riahstudio.com/v1/openapi.json`).

## Workflows

### 1. Search upcoming events
- **MCP:** `find_events` with `near`, `city`, or `lat`+`lng` (`radius_km`, default 25, max 250), plus `when` (`today`, `tonight`, `tomorrow`, `this_weekend`, `this_week`, `next_7_days`, `next_14_days`) or `from`/`to` (`YYYY-MM-DD`). Optional: `topic`, `free_only`, `limit`, `cursor`.
- **REST:** `GET https://events.riahstudio.com/v1/events?near=Berlin&when=this_weekend` (filters: `q`, `category`, `free=true`, `include_cancelled=true`, `limit` up to 200, `cursor`).
- **Disambiguate cities:** If a place name matches multiple cities (for example Portland, OR vs Portland, ME), inspect `meta.location.alternatives` or call `find_cities` (MCP param: `query`) / `GET /v1/cities?q=...` (REST param: `q`) and confirm the right city ID before narrowing results.
- **One event:** `get_event` or `GET /v1/events/{id}` (URL-encode colons such as `meetup:123`; use `GET /v1/event?id=...` if an ID contains slashes).

### 2. Personalized recommendations (`for_you`)
- Use `for_you` (MCP) or `POST https://events.riahstudio.com/v1/for-you` when the user shares tastes, dislikes, budget, or timing.
- Pass place + time window plus any of `likes`, `dislikes`, `liked_ids`, `hidden_ids`, `seen_ids`, `free_only`, `max_price`, `times` (`morning`, `afternoon`, `evening`, `late`), `days` (`weekday`, `weekend`), `home` (`{lat, lng}`), and `max_km`. Nothing about the user is stored server-side.

### 3. Live check before committing (`verify_event`)
- Before the user leaves for an event or buys tickets, call `verify_event` (MCP) or `GET https://events.riahstudio.com/v1/events/{id}/verify` (or `GET /v1/event/verify?id=...` if the ID contains slashes) to live-check the organizer's page for cancellation, sold-out status, or updated pricing.

### 4. Private group planning (`huddles`)
- Start: `start_huddle` (MCP: `near`/`city`/`lat`+`lng`, `when`, `title`, `expected_people`) or `POST /v1/huddles` → returns `huddle_id` (`id` in REST) and shareable `code` (valid 72 hours).
- Join: each participant's agent calls `join_huddle` (`huddle_id`, `code`, `name`, `free` time windows, `likes`, `dislikes`, `max_price`, `home`, `max_km`) or `POST /v1/huddles/{id}/join` → returns personal `token` and shared picks without exposing anyone's private answers.
- Check & vote: `huddle_status` (`huddle_id` + `code` or `token`, or `GET /v1/huddles/{id}` with `X-Huddle-Code`) and `huddle_vote` (`huddle_id`, `token`, `event_id`, `vote`, or `POST /v1/huddles/{id}/vote`).

## Attribution and accuracy rules

- **Always link** every recommended event to its organizer page (`url`) and credit `source.name`.
- **Direct users to the organizer page** for tickets, schedule changes, and final confirmation.
- **Never invent missing fields:** If `price`, `venue`, or `end` is `null`, say it is not listed or run `verify_event` instead of guessing.
- **Keep sponsored slots separate:** Any items in `meta.featured` are paid organizer placements; label them clearly and never blend them into organic results as unlabelled picks.

## Honest limits and pricing

- **Everyday search (`find_events`, `find_cities`, `get_event`) is free:** `60/min` and `1,000/day` without a key; `300/min` and `10,000/day` with a free key from `https://events.riahstudio.com/agents` (or `POST /v1/keys` with JSON `{"name": "your-agent"}`).
- **Smart checks (`for_you`, `verify_event`, `start_huddle`):** 25 free calls/day per caller. Past 25/day, calls require a funded key (`$0.005` for `for_you`, `$0.01` for `verify_event`, `$0.02` for `start_huddle`) or return HTTP `402 Payment Required`. Never initiate credit checkout without explicit user approval.

Source: [SideQuest World Events MCP](https://github.com/RiahStudio/sidequest-events-mcp) by Riah Studio (MIT).
