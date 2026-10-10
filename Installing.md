LizardKing runs from a source checkout. It needs:

- **Python 3.13** and [uv](https://docs.astral.sh/uv/)
- **ffmpeg** and **ffprobe** on your `PATH` (any recent build; with libx264,
  and NVENC if you want GPU transcoding)
- A **Chromium-based browser** (Chrome, Edge, Brave, Chromium) or Firefox
- A checkout of **wapyt** beside it, at the commit LizardKing pins

## Install

```bash
git clone https://github.com/WAwesome-AI/wa_pytincture_widgetset.git
git clone https://github.com/El-Iguana/lizardking_wapyt.git
cd lizardking_wapyt
git -C ../wa_pytincture_widgetset checkout "$(sed -n 's/^wapyt-ref = "\(.*\)"/\1/p' pyproject.toml)"
uv sync
../wa_pytincture_widgetset/scripts/dev_wheel.sh appcode
```

The last line builds the widgets the browser loads into `appcode/`. Run it
again whenever you update the wapyt checkout.

## Start it

```bash
uv run python service.py
```

It prints a link and opens it in your browser:

```
LizardKing: http://127.0.0.1:8777/lizardking/?key=…
```

The `key` lets your browser in (see [Security](Security)). After the first
visit the browser remembers it, so you can bookmark
`http://127.0.0.1:8777/lizardking/`.

Name files or folders to start playing them straight away:

```bash
uv run python service.py ~/Videos/film.mkv ~/Music/album/
```

`--no-browser` prints the link without opening it. Stop LizardKing with
**Ctrl+C**; any running transcodes stop with it.

## Update

```bash
git pull
git -C ../wa_pytincture_widgetset fetch
git -C ../wa_pytincture_widgetset checkout "$(sed -n 's/^wapyt-ref = "\(.*\)"/\1/p' pyproject.toml)"
uv sync
../wa_pytincture_widgetset/scripts/dev_wheel.sh appcode
```
