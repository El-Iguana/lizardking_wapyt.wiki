The code is in [El-Iguana/lizardking_wapyt](https://github.com/El-Iguana/lizardking_wapyt).
How it works and why is in
[docs/spec.md](https://github.com/El-Iguana/lizardking_wapyt/blob/main/docs/spec.md);
the pitfalls are in
[CLAUDE.md](https://github.com/El-Iguana/lizardking_wapyt/blob/main/CLAUDE.md).

## Layout

| Path | What |
|---|---|
| `service.py` | Starts everything: pyTincture, the media routes, the access key, the command line |
| `appcode/lizardking.py` | The page, in Python, run by Pyodide in the browser |
| `appcode/static/` | A little JavaScript (codec checks, snapshot, fit/zoom), CSS, the logo and the poster |
| `appcode/services/player_service.py` | The page's server calls: browse, prepare, info, positions, playlists |
| `appcode/services/media.py` | ffprobe and the direct-or-transcode decision |
| `appcode/services/transcode.py` | HLS transcoding sessions |
| `appcode/services/routes.py` | `/lk/file`, `/lk/hls`, `/lk/vtt`, `/lk/cover` |
| `appcode/services/subtitles.py`, `browse.py`, `playlists.py`, `store.py`, `tokens.py` | The rest |

## Tests

```bash
uv run --group dev pytest -q
uv run --with playwright python tests/e2e/ui_check.py
```

`pytest` covers the decision table, segment planning, the ffmpeg command line,
a real transcode with a seek, playlists, subtitles, the store, and two
pyTincture rules that would otherwise only fail at run time.

`tests/e2e/ui_check.py` makes its own media with ffmpeg, starts the server
and drives the page in Chromium: 29 checks, from the access key through
direct play, transcoding, seeking, audio tracks, folders, playlists and resume.
`CHROME=/path/to/chrome` picks a browser.

CI runs both on every push to `main` and every pull request.

## Two pyTincture rules worth knowing

- **Server calls are type-checked.** An argument that may be `None` must be
  annotated `int | None`, not `int = None`, or the call fails with 400.
- **A server-call module is re-run on every call.** Anything that must last
  (transcode sessions, tokens) lives in a plain module it imports.

## Contributing

Work on a branch and open a pull request against `main`. Changes to wapyt's
widgets go to [wa_pytincture_widgetset](https://github.com/WAwesome-AI/wa_pytincture_widgetset);
rebuild the widgets with `dev_wheel.sh` to try them here.
