# claude-skill-html-screenshot

Claude Code skill: Convert HTML files to high-resolution PNG screenshots using Playwright MCP.

## What it does

Takes any HTML file and exports it as a high-resolution PNG image. Built for design assets like posters, cards, reports, and landing pages.

## Key features

- **1x-4x scale factor** via `deviceScaleFactor` — 2x for Retina, 3x for print-quality
- **Element-level capture** — screenshots `body` element (not full page) to avoid whitespace
- **Image preloading** — detects external images, downloads them locally before capture
- **Batch export** — multiple HTML files in a single context
- **Font rendering** — waits for Google Fonts and other external fonts to load

## Install

```bash
claude skill install wangmhao/claude-skill-html-screenshot
```

Or manually copy `SKILL.md` to `~/.claude/skills/html-screenshot/SKILL.md`.

## Requirements

- [Claude Code](https://claude.com/claude-code) with [Playwright MCP server](https://github.com/anthropics/mcp-playwright) configured
- Python 3 (for local HTTP server)

## Usage

In Claude Code, just ask:

- "Convert this HTML to a PNG image"
- "Screenshot this poster at 3x resolution"
- "Export all HTML files in this folder as images"
- "HTML转图片" / "生成海报截图" / "导出高清图"

## How it works

1. Starts a local HTTP server (Playwright doesn't support `file://` protocol)
2. Scans HTML for external images and downloads them locally (external images fail due to CORS, hotlink protection, and missing cache in new browser contexts)
3. Creates a Playwright browser context with the specified `deviceScaleFactor`
4. Waits for all images and fonts to load
5. Screenshots the `body` element (not full page — avoids side margins)
6. Reports output dimensions and file size

### Why `newContext` instead of CDP?

We use `browser.newContext({ deviceScaleFactor: N })` instead of CDP's `Emulation.setDeviceMetricsOverride`. The CDP approach is unreliable — it doesn't consistently apply the scale factor. Creating a new context with `deviceScaleFactor` is deterministic and produces correct pixel density every time.

### Why `body` element instead of `fullPage`?

`page.screenshot({ fullPage: true })` captures the entire viewport width, which adds whitespace margins around narrow content (e.g., a 420px poster in a 1920px viewport). `page.locator('body').screenshot()` captures exactly the content boundary.

## License

MIT
