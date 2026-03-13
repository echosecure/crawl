# crawl

A [Claude Code plugin](https://docs.anthropic.com/en/docs/claude-code/skills) that crawls websites using Cloudflare's [Browser Rendering crawl API](https://developers.cloudflare.com/browser-rendering/rest-api/crawl-endpoint/). Returns page content as Markdown, HTML, or structured JSON.

## What it does

When triggered, the skill will:

1. Start an async crawl job via Cloudflare's API
2. Poll until the job completes
3. Fetch all results with automatic pagination
4. Return a summary of crawled pages with their content

Supports JavaScript rendering, sitemap-based discovery, URL pattern filtering, and LLM-powered JSON extraction.

## Install

```bash
claude install-plugin /path/to/crawl
```

Or add as a git-based plugin:

```bash
claude install-plugin https://github.com/echosecure/crawl
```

## Setup

### 1. Cloudflare API token

Create an API token at [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) with **Browser Rendering - Edit** permission.

### 2. Environment variables

Add your credentials to `~/.env`:

```bash
CLOUDFLARE_ACCOUNT_ID=your_account_id
CLOUDFLARE_API_TOKEN=your_api_token
```

Lock down permissions:

```bash
chmod 600 ~/.env
```

## Usage

Ask Claude Code to crawl a website naturally:

- "crawl https://example.com"
- "scrape the docs section of this site, up to 50 pages"
- "crawl this site without JS rendering for speed"
- "crawl and extract structured JSON with product names and prices"
- "crawl only pages matching /blog/*"

The skill picks sensible defaults (limit 10-20 pages, markdown format, JS rendering on).

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `url` | (required) | Starting URL |
| `limit` | 10 | Max pages (up to 100,000) |
| `depth` | 100,000 | Max link depth from start URL |
| `source` | `all` | URL discovery: `all`, `sitemaps`, `links` |
| `formats` | `["HTML"]` | Output: `HTML`, `Markdown`, `JSON` |
| `render` | `true` | Execute JavaScript (`false` for fast static fetch) |
| `options.includePatterns` | - | Wildcard URL patterns to include |
| `options.excludePatterns` | - | Wildcard URL patterns to exclude |
| `options.includeSubdomains` | `false` | Follow subdomain links |
| `options.includeExternalLinks` | `false` | Follow external links |
| `jsonOptions.prompt` | - | LLM prompt for structured JSON extraction |

See the [Cloudflare docs](https://developers.cloudflare.com/browser-rendering/rest-api/crawl-endpoint/) for the full parameter reference.

## Pricing

The crawl endpoint uses Cloudflare's [Browser Rendering pricing](https://developers.cloudflare.com/browser-rendering/pricing/). The REST API is charged on browser hours only (no concurrency fee).

| Plan | Included | Overage |
|------|----------|---------|
| Workers Free | 10 min/day | N/A |
| Workers Paid ($5/mo) | 10 hrs/month | $0.09/hr |

### Crawl-specific limits

| | Workers Free | Workers Paid |
|--|--------------|--------------|
| Crawl jobs per day | 5 | No fixed limit |
| Max pages per crawl | 100 | No fixed limit |
| API requests per minute | 6 | 600 |

For most use cases this is very cheap. A 50-hour month on the paid plan costs $3.60 in overage. Setting `render: false` for static sites reduces browser time significantly.

## Requirements

- A Cloudflare account with Browser Rendering access
- `curl` and `jq` available on your system
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI

## Limitations

- Respects `robots.txt` (blocked pages return `status: "disallowed"`)
- Cannot bypass CAPTCHAs, Turnstile, or bot management
- Crawl results are retained for 14 days
- `render: true` uses Browser Rendering pricing; `render: false` runs on Workers (cheaper)

## License

MIT
