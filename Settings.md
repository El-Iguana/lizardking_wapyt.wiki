Most settings are in the menus and are remembered by themselves: volume and
mute, dark or light, the playlist panel, repeat and shuffle, resume on or off,
and the last folder you opened.

The rest are environment variables, set when you start LizardKing:

```bash
LIZARDKING_PORT=9000 uv run python service.py
```

| Variable | Default | What it does |
|---|---|---|
| `LIZARDKING_PORT` | `8777` | The port. LizardKing always listens on 127.0.0.1 only. |
| `LIZARDKING_ENCODER` | `auto` | `auto` uses NVENC if it works, else libx264. Or name any ffmpeg H.264 encoder: `libx264`, `h264_nvenc`. |
| `LIZARDKING_DATA` | `~/.local/share/lizardking` | Where recent files, positions, settings and the access key are kept. |
| `LIZARDKING_CACHE` | `~/.cache/lizardking` | Where transcodes and converted subtitles are written. Emptied at start and stop. |
| `LIZARDKING_FFMPEG` | `ffmpeg` | The ffmpeg to use. |
| `LIZARDKING_FFPROBE` | `ffprobe` | The ffprobe to use. |
| `LIZARDKING_NO_KEY` | unset | `1` turns the access key off (see [Security](Security)). |
| `LIZARDKING_LOG_LEVEL` | `warning` | How much the server prints: `info` shows every request. |

## Where things are kept

`~/.local/share/lizardking/`:

- `state.json`: recent files, resume positions and settings. Delete it to
  start afresh.
- `access.key`: the key in LizardKing's link.
