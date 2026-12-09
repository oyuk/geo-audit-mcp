# GEO & Agentic SEO Audit MCP Server (llms.txt, AI Crawlers, JSON-LD & Fix-Ready Patches)

**Instant, Standby-ready MCP Server and Apify Actor** that audits any website for **Generative Engine Optimization (GEO)**, **Answer Engine Optimization (AEO)**, and **Agentic SEO** — and generates copy-pasteable code patches (`robots.txt`, `/llms.txt`, connected JSON-LD `@graph`, and `<head>` meta tags) so AI coding agents like **Claude Code**, **Cursor**, and **Claude Desktop** can fix issues in one step.

Unlike legacy batch SEO crawlers that return static scorecards, this server runs natively in **Apify Standby Mode (Streamable HTTP)** for 1–3 second tool responses and structured Fix-Ready outputs.

---

## Why Use This MCP Server?

AI answer engines (ChatGPT Search, Perplexity, Claude Search, Google AI Overviews, Copilot) discover and cite pages differently from classic blue-link crawlers. A single misconfigured `robots.txt` rule, missing `llms.txt`, client-side-only React shell, or disconnected JSON-LD block can silently erase your brand from AI answers.

This MCP Server checks all **5 technical GEO pillars** on a transparent **0–100 scale**:

| Pillar | Weight | What Is Audited |
| :--- | :---: | :--- |
| **1. AI Crawler Access** | 25 pts | Distinguishes **AI Search/Retrieval bots** (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`, `Claude-User`, `Googlebot`, `Bingbot`, `Applebot`) from **AI Training bots** (`GPTBot`, `ClaudeBot`, `Google-Extended`, `CCBot`, `Bytespider`, `Meta-ExternalAgent`, `Amazonbot`) using RFC 9309 longest-match rules + `noindex`/`nosnippet`/`noai` checks. |
| **2. Structured Data (JSON-LD)** | 20 pts | Validates JSON-LD syntax, detects `Organization`/`Person`/`Article`/`Product`/`FAQPage`/`BreadcrumbList`, checks `sameAs` knowledge-graph links and `@id` graph connectivity. |
| **3. Extractability & Citability** | 25 pts | Detects CSR empty-shell SPAs invisible to non-JS bots, checks semantic HTML5 landmarks (`<main>`, `<article>`, `<section>`), Inverted Pyramid H2 direct-answer structure, tables/lists, visible freshness dates, authorship, and external citation links. |
| **4. `/llms.txt` Manifest** | 10 pts | Verifies `/llms.txt` and `/llms-full.txt` existence (rejecting HTML 404 fallbacks), H1 header, blockquote summary, section structure, and Markdown links. |
| **5. Technical SEO Baseline** | 20 pts | Title length, meta description, canonical tag, single H1, `lang`, OGP tags, and raw HTML response time (TTFB). |

---

## Available MCP Tools & Pricing (Pay-Per-Event)

| Tool Name | Purpose | Price |
| :--- | :--- | :---: |
| `audit_geo_page` | Full 0–100 GEO/AEO/SEO audit of a single URL + prioritized issues + Markdown summary | $0.03 / call |
| `generate_geo_fixes` | Audits a URL and outputs ready-to-paste `robots.txt`, `/llms.txt`, JSON-LD `@graph`, and `<head>` patches | $0.03 / call |
| `compare_geo_competitors` | Benchmarks your URL against 1–3 competitors with pillar-by-pillar gaps and advantages | $0.08 / call |
| `audit_site_batch` | Discovers up to 50 pages via `sitemap.xml` and outputs a prioritized site-wide backlog | $0.015 / page |

---

## Connect to Claude Desktop, Cursor, or Claude Code (MCP)

Add the following to your `.mcp.json` or `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "geo-audit": {
      "url": "https://oyukd--geo-audit-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

Example prompts for your AI coding agent:
- *"Run `audit_geo_page` on https://mysite.com and summarize the critical GEO blockers."*
- *"Call `generate_geo_fixes` on https://mysite.com and apply the `llms.txt` and JSON-LD patches to this repo."*
- *"Use `compare_geo_competitors` to compare https://mysite.com against https://competitor1.com and https://competitor2.com."*

---

## Sample Output (`audit_geo_page`)

```json
{
  "url": "https://example.com/",
  "final_url": "https://example.com/",
  "status_code": 200,
  "response_time_ms": 215,
  "overall_score": 82,
  "grade": "B",
  "category_scores": {
    "crawler_access": 25,
    "structured_data": 16,
    "extractability_citability": 19,
    "llms_manifest": 4,
    "technical_seo": 18
  },
  "top_priorities": [
    "[MEDIUM] /llms.txt manifest not found at site root",
    "[LOW] JSON-LD entities are not linked via @id graph"
  ]
}
```

---

## Frequently Asked Questions

**Does this tool scrape protected or paywalled content?**
No. It only inspects publicly accessible HTML, `robots.txt`, `sitemap.xml`, and `llms.txt` for URLs you explicitly submit for auditing. Private/local IP ranges are blocked for security.

**Can I run it via n8n, Make, or standard Apify API?**
Yes. In addition to Standby MCP Mode, you can run it as a standard Apify Actor using the input form (`audit_page`, `generate_fixes`, `compare_competitors`, `audit_site_batch`).

---

## Related Standby MCP Tools by `oyukd`
* **[PDF & Document to Markdown / RAG Chunks MCP](https://apify.com/oyukd/doc-to-markdown-mcp)** — Convert PDF, DOCX, XLSX, PPTX, CSV, and HTML into clean LLM-ready Markdown, heading-aware RAG chunks, and structured JSON tables.
