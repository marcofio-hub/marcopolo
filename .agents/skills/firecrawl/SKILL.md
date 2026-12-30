---
name: firecrawl
description: >-
  Guides live web research, scraping, crawling, site mapping, and structured
  data extraction using Firecrawl (MCP or CLI). Use when the task involves
  searching the web for current information, turning web pages into clean
  Markdown, extracting structured JSON from sites, mapping URLs, or building
  Firecrawl integrations into an app or agent.
---

# Firecrawl

Use Firecrawl to retrieve clean, LLM-ready Markdown or structured data from the
web—either at runtime via the Firecrawl MCP/CLI or when integrating Firecrawl
into your application code.

## Choose the Right Primitive

| Goal | Primitive |
| :--- | :--- |
| Find relevant pages or live sources | **Search** (`search`) |
| Read a single known URL as clean Markdown | **Scrape** (`scrape`) |
| Extract typed fields/schema from one or more pages | **Scrape with JSON/schema extract** |
| Discover URLs across a domain before scraping | **Map** (`map`) |
| Collect content across many linked pages (e.g., docs) | **Crawl** (`crawl`) |
| Interact with a dynamic/JS-heavy page before extracting | **Browser / Actions** |

## Workflow

1. **Start small and targeted**
   - Prefer `search` to locate authoritative URLs, then `scrape` only the pages
     you need.
   - Use `map` before `crawl` so you can filter URLs by path or pattern and
     avoid wasting credits or blowing up context.

2. **Keep outputs token-efficient**
   - Request Markdown (main content only) instead of raw HTML.
   - When you only need specific facts (prices, dates, locations, hours,
     policies), use structured extraction with a tight schema rather than
     dumping entire pages into context.

3. **Handle errors and dynamic pages cleanly**
   - Respect site rate limits and access controls; never attempt to bypass
     CAPTCHAs or paywalls.
   - For client-rendered pages, allow rendering/wait time before scraping, and
     surface clear fallbacks when a page is blocked or unreachable.

4. **Integrating Firecrawl in code**
   - Store `FIRECRAWL_API_KEY` in environment variables (never hardcode or
     commit secrets).
   - Set explicit limits on `crawl` jobs (page cap, path include/exclude,
     timeout) and validate extracted JSON against your app's schema.
   - Cache stable scraped data (e.g., destination guides, venue details) to
     reduce latency and API cost.
