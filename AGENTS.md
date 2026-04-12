# AGENTS.md — SearXNG

Self-hosted meta search engine. Aggregates results from multiple search engines.

## Key Facts
- **Port**: 127.0.0.1:8080 | **URL**: search.cp7.dev
- **Compose**: `/home/chris/searxng/docker-compose.yml`
- **Config**: `/home/chris/searxng/searxng/settings.yml`
- **Restart**: `cd /home/chris/searxng && docker compose restart`
- **Health**: `curl -s http://127.0.0.1:8080/healthz`

## Components
| Container | Image | Purpose |
|-----------|-------|---------|
| `searxng` | `searxng/searxng:latest` | Search engine (port 8080, 512MB limit) |
| `searxng-redis` | `valkey/valkey:8-alpine` | Rate limiting + caching (128MB limit) |

## What Depends on It
- **Firecrawl** — uses SearXNG as search backend for web_search tool
- **Hermes Agent** — `web_search` tool routes through Firecrawl → SearXNG
- **CP7 Dashboard** — Services tab shows SearXNG status

## Engine Configuration (settings.yml)
- **Enabled**: Google (weight 2), Bing (weight 1.5), Brave
- **Disabled**: DuckDuckGo (CAPTCHA issues — see [searxng-ddg-captcha-fix skill])
- **Timeout**: `request_timeout: 5.0s`, `max_request_timeout: 10.0s`
- **Limiter**: disabled (single-user instance)
- **Formats**: HTML + JSON

## What Breaks If It Dies
- `web_search` tool returns no results (agent can't search the web)
- Dashboard services tab shows SearXNG as down
- No impact on other services

## Gotchas
- DuckDuckGo disabled due to CAPTCHA rate limiting — do not re-enable without testing
- Valkey (Redis fork) required — SearXNG won't start without it
- Config changes require container restart, not just SIGHUP
