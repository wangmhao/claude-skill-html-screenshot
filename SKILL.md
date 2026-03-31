---
name: html-screenshot
description: Convert HTML files to high-resolution PNG screenshots using Playwright. Use when the user wants to export, screenshot, or capture HTML pages — posters, reports, cards, emails, landing pages — as PNG images. Also use when the user says "生成图片", "导出截图", "HTML转图片", "海报截图". Supports 1x-4x scale factor, element-level capture, image preloading, and batch export.
allowed-tools: Bash, Read, Glob, Grep, mcp__playwright__browser_navigate, mcp__playwright__browser_run_code, mcp__playwright__browser_snapshot
compatibility: Requires Playwright MCP server configured. Verification step uses macOS `sips` command; on Linux use `identify` (ImageMagick) instead.
---

# HTML to Screenshot Converter

将 HTML 文件导出为高清 PNG 截图，基于 Playwright。

## 输入

用户提供 HTML 文件路径（或多个路径）。

如果没有提供路径，询问用户要截图哪个 HTML 文件。

## 依赖

- **Playwright MCP** — 必须已配置 playwright MCP server
- **Python 3** — 用于启动本地 HTTP server（`python3 -m http.server`）

## 参数

从用户输入中解析：
- **输入文件** — `.html` 文件路径（必填）
- **缩放倍数** — 1-4（可选，默认 2）
- **输出路径** — （可选，默认与输入文件同目录同名 `.png`）
- **CSS 选择器** — 截取特定元素（可选，默认 `body`）

## 转换步骤

### Step 1: 启动本地 HTTP Server

Playwright 不支持 `file://` 协议，必须通过 HTTP 访问。

```bash
# 检查是否已有 server 运行（复用已有的）
lsof -ti:8765 2>/dev/null && echo "server running" || echo "starting server"

# 在 HTML 文件所在目录启动 server（后台运行）
cd <html-file-directory>
python3 -m http.server 8765 &
```

### Step 2: 检查并本地化图片资源

用 Grep 工具查找 HTML 中引用的图片：

```
pattern: src="[^"]*\.(png|jpg|jpeg|gif|svg|webp)"
path: <html-file>
```

处理规则：
- **外链图片**（http/https）→ 用 `curl -sL` 下载到本地，改 HTML 中的 `src` 为相对路径。外链图片不可靠：防盗链、CDN 超时、新 browser context 无缓存，所以必须本地化。
- **本地相对路径** → 确认文件存在
- **Base64 内联** → 无需处理

### Step 3: 截图

用 `browser.newContext()` 创建独立上下文，通过 `deviceScaleFactor` 控制清晰度。不要用 CDP 的 `Emulation.setDeviceMetricsOverride`，它不稳定。

```javascript
async (page) => {
  const browser = page.context().browser();
  const context = await browser.newContext({
    viewport: { width: <width>, height: 800 },
    deviceScaleFactor: <scale>
  });
  const newPage = await context.newPage();

  await newPage.goto('http://localhost:8765/<filename>.html');

  // 等待所有图片加载完成
  await newPage.waitForFunction(() => {
    const images = document.querySelectorAll('img');
    return Array.from(images).every(img => img.complete && img.naturalWidth > 0);
  }, { timeout: 5000 }).catch(() => {});

  // 额外等待字体渲染（Google Fonts 等外部字体需要时间）
  await newPage.waitForTimeout(500);

  const element = newPage.locator('<selector>');
  await element.screenshot({
    path: '<output-path>',
    type: 'png'
  });

  await context.close();
  return 'done';
}
```

**缩放倍数参考：**

| scale | 像素倍数 | 适用场景 |
|-------|---------|---------|
| 1 | 1x | 快速预览 |
| 2 | 2x Retina | 手机/朋友圈分享（推荐） |
| 3 | 3x | 印刷/高清大图 |
| 4 | 4x | 超高清（文件较大） |

**关键细节：**
- 用元素截图（`locator('body').screenshot()`），不用 `fullPage: true`，后者会导致两侧空白
- viewport width 要与 HTML 的 `max-width` 一致（如海报 420px），避免布局偏移
- 批量截图时复用同一个 context，避免反复创建/销毁

### Step 4: 验证输出

```bash
# macOS
ls -lh <output.png>
sips -g pixelWidth -g pixelHeight <output.png>

# Linux（如 macOS 不可用）
# identify <output.png>
```

报告：文件路径、像素尺寸、文件大小。

## 批量模式

多个文件在同一个 context 中依次截图：

```javascript
for (const file of files) {
  await newPage.goto(`http://localhost:8765/${file}`);
  await newPage.waitForFunction(() => {
    const images = document.querySelectorAll('img');
    return Array.from(images).every(img => img.complete && img.naturalWidth > 0);
  }, { timeout: 5000 }).catch(() => {});
  await newPage.waitForTimeout(500);
  await newPage.locator('body').screenshot({
    path: file.replace('.html', '.png'),
    type: 'png'
  });
}
```

## 常见问题

- **图片丢失** — 外链图片需先下载到本地（见 Step 2）
- **字体不对** — Google Fonts 等外部字体需增加等待时间到 1000ms
- **截图有空白边距** — 用 `body` 元素截图，不用 `fullPage`
- **尺寸不对** — 检查 viewport width 是否匹配 HTML 的 max-width
- **端口占用** — `lsof -ti:8765 | xargs kill -9` 后重启 server
- **file:// 不工作** — Playwright MCP 禁止 file:// 协议，必须用 HTTP server
