<!-- agents-md: v1 -->
# AGENTS.md — SearXNG

Self-hosted metasearch engine aggregating Google, Bing, and Brave results as HTML and JSON.

Done means: `curl -s http://127.0.0.1:8080/healthz` returns ok and a test query returns results.

## Related Projects

| Project | Path | Via | Contract | You may |
|---|---|---|---|---|
| _(none)_ | — | — | — | — |

## Key Facts

- **Port**: 127.0.0.1:8080 (verified listening) — restart with `docker compose restart` from this directory
- **Compose**: `docker-compose.yml` — `searxng` (512MB cap) plus `searxng-redis` Valkey cache (128MB cap); SearXNG will not start without Valkey
- **Config**: `searxng/settings.yml` — Google (weight 2), Bing (1.5), Brave enabled; DuckDuckGo disabled; limiter off; timeouts 5s/10s
- **Containers**: `searxng` + `searxng-redis`; both have healthchecks and capped json-file logs

## Go live

Config changes need a container restart, not SIGHUP:

```bash
docker compose restart
```

## Rules

- Keep DuckDuckGo disabled until a throttling fix is proven — it gets CAPTCHA rate-limited when enabled.

## Gotchas

- `SEARXNG_BASE_URL` and `SEARXNG_REDIS_URL` are set in `docker-compose.yml`, not in `searxng/settings.yml`.
- The bundled secret in `searxng/settings.yml` is instance config, not a shared credential — do not reuse it elsewhere.
