---
name: crawl
description: Crawl websites using Cloudflare's Browser Rendering crawl API. Returns page content as Markdown, HTML, or JSON. Handles JavaScript rendering, sitemap discovery, and pagination. Use when the user wants to crawl a website, scrape pages, extract content from multiple URLs, or build a dataset from a site.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebFetch
  - Glob
  - Grep
---

# Cloudflare Crawl Skill

Crawl websites using Cloudflare's Browser Rendering REST API. This skill starts async crawl jobs, polls for completion, and returns structured content.

## Prerequisites

The user must have these environment variables set (check `~/.env`, `.env`, or ask):

- `CLOUDFLARE_ACCOUNT_ID` — Cloudflare account ID
- `CLOUDFLARE_API_TOKEN` — API token with "Browser Rendering - Edit" permission

Load and export them before every API call:

```bash
set -a && { source ~/.env 2>/dev/null || source .env 2>/dev/null || true; } && set +a
```

**Every Bash tool call that hits the API must start with this line.** Shell state does not persist between Bash tool calls, so you must re-source every time.

If either variable is missing, stop and ask the user to provide them.

**Security:** `~/.env` must be owner-only (`chmod 600 ~/.env`). Never echo, log, or write the API token to files or stdout.

## API Reference

**Base URL:** `https://api.cloudflare.com/client/v4/accounts/${CLOUDFLARE_ACCOUNT_ID}/browser-rendering/crawl`

### Start a Crawl (POST)

```bash
curl -s -X POST "https://api.cloudflare.com/client/v4/accounts/${CLOUDFLARE_ACCOUNT_ID}/browser-rendering/crawl" \
  -H "Authorization: Bearer ${CLOUDFLARE_API_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "<start_url>",
    "limit": 10,
    "formats": ["markdown"]
  }'
```

**Response:** `{"success": true, "result": "<job_id>"}`

### Poll for Results (GET)

```bash
curl -s -X GET "https://api.cloudflare.com/client/v4/accounts/${CLOUDFLARE_ACCOUNT_ID}/browser-rendering/crawl/<job_id>?limit=10&cursor=0" \
  -H "Authorization: Bearer ${CLOUDFLARE_API_TOKEN}"
```

**Response fields:**
- `result.status` — `running`, `completed`, `errored`, `cancelled_due_to_timeout`, `cancelled_due_to_limits`, `cancelled_by_user`
- `result.total` — total pages found
- `result.finished` — pages crawled so far
- `result.records[]` — array of crawled pages
- `result.cursor` — pagination cursor for next batch

Each record contains:
- `url` — page URL
- `status` — `completed`, `disallowed`, `errored`
- `markdown` / `html` / `json` — content in requested format
- `metadata.status` — HTTP status code
- `metadata.title` — page title

### Cancel a Crawl (DELETE)

```bash
curl -s -X DELETE "https://api.cloudflare.com/client/v4/accounts/${CLOUDFLARE_ACCOUNT_ID}/browser-rendering/crawl/<job_id>" \
  -H "Authorization: Bearer ${CLOUDFLARE_API_TOKEN}"
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| url | string | (required) | Starting URL |
| limit | number | 10 | Max pages to crawl (max: 100,000) |
| depth | number | 100,000 | Max link depth from start URL |
| source | string | "all" | URL discovery: `all`, `sitemaps`, `links` |
| formats | array | ["HTML"] | Output formats: `HTML`, `Markdown`, `JSON` |
| render | boolean | true | Execute JS; set `false` for fast static fetch |
| maxAge | number | 86400 | Cache TTL in seconds (max: 604,800) |
| modifiedSince | number | — | Unix timestamp, only return modified pages |
| options.includeExternalLinks | boolean | false | Follow links to other domains |
| options.includeSubdomains | boolean | false | Follow links to subdomains |
| options.includePatterns | array | — | Wildcard URL patterns to include |
| options.excludePatterns | array | — | Wildcard URL patterns to exclude |
| jsonOptions.prompt | string | — | LLM prompt for JSON extraction |
| jsonOptions.response_format | object | — | JSON schema for structured extraction |

Advanced: `authenticate`, `cookies`, `gotoOptions`, `userAgent`, `setExtraHTTPHeaders`, `waitForSelector`, `rejectResourceTypes`.

## Execution Steps

When the user asks to crawl a site:

### 1. Load credentials

```bash
set -a && { source ~/.env 2>/dev/null || source .env 2>/dev/null || true; } && set +a
echo "Account ID: ${CLOUDFLARE_ACCOUNT_ID:+(set)}"
echo "API Token: ${CLOUDFLARE_API_TOKEN:+(set)}"
```

### 2. Start the crawl

Choose parameters based on what the user wants:
- **Quick content grab** — `limit: 1`, `formats: ["markdown"]`, `render: false`
- **Section crawl** — `limit: 10-50`, use `includePatterns` to scope
- **Full site crawl** — higher `limit`, `source: "sitemaps"` for efficiency
- **Structured data** — `formats: ["JSON"]` with `jsonOptions.prompt`

### 3. Poll until complete

Poll every 5 seconds for small crawls, 15 seconds for large ones. Use `jq` to check status:

```bash
JOB_ID="<id>"
while true; do
  RESPONSE=$(curl -s -X GET \
    "https://api.cloudflare.com/client/v4/accounts/${CLOUDFLARE_ACCOUNT_ID}/browser-rendering/crawl/${JOB_ID}?limit=1" \
    -H "Authorization: Bearer ${CLOUDFLARE_API_TOKEN}")
  STATUS=$(echo "$RESPONSE" | jq -r '.result.status')
  FINISHED=$(echo "$RESPONSE" | jq -r '.result.finished')
  TOTAL=$(echo "$RESPONSE" | jq -r '.result.total')
  echo "Status: $STATUS | Progress: $FINISHED/$TOTAL"
  [ "$STATUS" != "running" ] && break
  sleep 5
done
```

### 4. Fetch all results with pagination

```bash
CURSOR=0
PAGE_SIZE=10
while true; do
  RESPONSE=$(curl -s -X GET \
    "https://api.cloudflare.com/client/v4/accounts/${CLOUDFLARE_ACCOUNT_ID}/browser-rendering/crawl/${JOB_ID}?limit=${PAGE_SIZE}&cursor=${CURSOR}" \
    -H "Authorization: Bearer ${CLOUDFLARE_API_TOKEN}")
  echo "$RESPONSE" | jq '.result.records[]'
  NEXT=$(echo "$RESPONSE" | jq -r '.result.cursor // empty')
  [ -z "$NEXT" ] && break
  CURSOR=$NEXT
done
```

### 5. Output results

- Write crawled content to files if the user wants to save it
- Summarize what was crawled (URLs, page count, any errors)
- If pages have `status: "disallowed"`, note they were blocked by robots.txt

## Important Notes

- **Async** — Crawls run in the background. Always poll to completion.
- **robots.txt** — The API respects robots.txt. Blocked pages show `status: "disallowed"`.
- **Bot protection** — Cannot bypass CAPTCHAs, Turnstile, or bot management.
- **Retention** — Results available for 14 days after completion.
- **Billing** — `render: true` uses Browser Rendering pricing; `render: false` runs on Workers (cheaper).
- **Pattern priority** — `excludePatterns` takes precedence over `includePatterns`.
- **User-Agent** — Default is `CloudflareBrowserRenderingCrawler/1.0`.
