# ClipACanvas for Gemini CLI

Render HTML/CSS/JavaScript animations to MP4 video using Playwright and FFmpeg — directly from your AI coding sessions.

## Install

```bash
gemini extensions install github.com/mechreaper007x/ClipACanvas-gemini
```

Or from a specific ref:

```bash
gemini extensions install github.com/mechreaper007x/ClipACanvas-gemini --ref=v1.0.0
```

## What it does

Exposes two MCP tools to Gemini CLI:

- **`render_video`** — render HTML/CSS/JS to MP4, returned as base64
- **`render_video_to_file`** — render directly to an output file path

## Quick start

```javascript
const video = await tools.clipacanvas.render_video({
  code: `<!DOCTYPE html><html><style>
    body { margin: 0; height: 100vh; display: flex; align-items: center; justify-content: center; background: #0f0f23; }
    .loader { width: 60px; height: 60px; border: 4px solid #4ecdc4; border-top-color: transparent; border-radius: 50%; animation: spin 1s linear infinite; }
    @keyframes spin { to { transform: rotate(360deg); } }
  </style><div class="loader"></div></html>`,
  width: 540,
  height: 540,
  max_duration: 3
});
```

## Requirements

- Python 3.10+
- FFmpeg
- `uv` or `uvx` (install via `pip install uv`)

## See also

- [clipacanvas-mcp on PyPI](https://pypi.org/project/clipacanvas-mcp/) — standalone MCP package
- [ClipACanvas website](https://clipacanvas.vercel.app) — desktop app, TUI, and full documentation

## License

MIT