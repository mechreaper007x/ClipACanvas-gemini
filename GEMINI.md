# ClipACanvas for Gemini CLI

Render HTML, CSS, and JavaScript animations to MP4 video using Playwright and FFmpeg — directly from your AI coding sessions.

## Available Tools

### `render_video`
Renders HTML/CSS/JS code to an MP4 video, returned as base64.

**Arguments:**
```json
{
  "code": "<!DOCTYPE html><html>...</html>",
  "width": 540,
  "height": 960,
  "bitrate": "5M",
  "frame_rate": 60,
  "max_duration": 12
}
```

### `render_video_to_file`
Same as `render_video` but saves directly to an output file path.

**Arguments:**
```json
{
  "code": "<!DOCTYPE html><html>...</html>",
  "output_path": "/absolute/path/to/video.mp4",
  "width": 540,
  "height": 960,
  "bitrate": "5M",
  "frame_rate": 60
}
```

## Configuration

The following environment variables are supported (set in `settings.json` or via `.env`):

| Variable | Default | Description |
|---|---|---|
| `CLIPACANVAS_FFMPEG_EXE` | auto-detect | Path to FFmpeg executable |
| `CLIPACANVAS_BROWSERS_PATH` | auto-detect | Path to Playwright browsers |
| `CLIPACANVAS_MAX_DURATION` | `12` | Max render duration in seconds |
| `CLIPACANVAS_DEFAULT_WIDTH` | `540` | Default video width |
| `CLIPACANVAS_DEFAULT_HEIGHT` | `960` | Default video height |
| `CLIPACANVAS_DEFAULT_BITRATE` | `5M` | Default FFmpeg bitrate |
| `CLIPACANVAS_DEFAULT_FRAME_RATE` | `60` | Default frame rate |

## Examples

Generate a video from an animated CSS gradient:
```javascript
await tools.clipacanvas.render_video({
  code: `<!DOCTYPE html><html><style>
    body { margin: 0; height: 100vh; display: flex; align-items: center; justify-content: center; }
    .box { width: 100px; height: 100px; background: linear-gradient(45deg, #ff6b6b, #4ecdc4); animation: spin 2s linear infinite; }
    @keyframes spin { 100% { transform: rotate(360deg); } }
  </style><div class="box"></div></html>`,
  width: 540,
  height: 540,
  max_duration: 4
});
```

## Requirements

- Python 3.10+
- FFmpeg
- `uvx` (comes with the `uv` toolchain) — installed automatically when you install via `uv tool install clipacanvas-mcp`
- Playwright Chromium (auto-installed on first render, or manually via `python -m playwright install chromium`)

## Troubleshooting

If you get `uvx: command not found`, install `uv` first:
```bash
pip install uv
# or
curl -LsSf https://astral.sh/uv/install.sh | sh
```

On Windows, use the full path or ensure `uvx` is in your PATH after installing uv.