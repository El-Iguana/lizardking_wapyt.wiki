LizardKing is a stand-alone desktop app: it runs in its own window via
Electron, from a source checkout. It needs:

- **Python 3.13** and [uv](https://docs.astral.sh/uv/)
- **ffmpeg** and **ffprobe** on your `PATH` (any recent build; with libx264,
  and NVENC if you want GPU transcoding)
- **Node.js** (`npm`) for the Electron desktop app; or, without it, a
  Chromium-based browser (Chrome, Edge, Brave, Chromium) or Firefox
- A checkout of **wapyt** beside it, at the commit LizardKing pins

## Install

```bash
git clone https://github.com/WAwesome-AI/wa_pytincture_widgetset.git
git clone https://github.com/El-Iguana/lizardking_wapyt.git
cd lizardking_wapyt
git -C ../wa_pytincture_widgetset checkout "$(sed -n 's/^wapyt-ref = "\(.*\)"/\1/p' pyproject.toml)"
uv sync
../wa_pytincture_widgetset/scripts/dev_wheel.sh appcode
desktop/install.sh
```

`dev_wheel.sh` builds the widgets the interface loads into `appcode/`; run it
again whenever you update the wapyt checkout. `desktop/install.sh` installs
Electron, the icon and the **LizardKing** entry in your application menu; run it
again if you move the folder.

## Start it

Start **LizardKing** from your application menu. You can also open video and
audio files with it from your file manager, or name them in a terminal:

```bash
desktop/node_modules/electron/dist/electron desktop ~/Videos/film.mkv ~/Music/album/
```

Electron starts LizardKing's server on a free port on this computer only and
shows it in its own window. Closing the window stops the server and any
running transcodes. **F12** opens the developer tools if something goes wrong.

## In a browser instead

```bash
uv run python service.py
```

It prints a link and opens it in your browser:

```
LizardKing: http://127.0.0.1:8777/lizardking/
```

There is no login and no key; `localhost:8777` works too, and you can bookmark
it.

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
desktop/install.sh
```
