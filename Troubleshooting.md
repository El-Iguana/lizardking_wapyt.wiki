## The page stays blank or says it failed to start

- Did you build the widgets? `../wa_pytincture_widgetset/scripts/dev_wheel.sh appcode`,
  then restart. Do it again after updating wapyt.
- Is wapyt at the pinned commit? See [Installing](Installing#update).
- The first start downloads nothing, but loading Python in the browser takes
  a few seconds; later starts are faster.

## "Address already in use"

Another LizardKing (or another program) has port 8777. Stop it, or start this
one with `LIZARDKING_PORT=8778`.

## A file won't play

Open **Tools → Media Information** (**Ctrl+I**):

- **Not playable**: ffprobe found no audio or video, or the file has no
  duration and needs transcoding (some broken or still-downloading files).
- **Transcoded** but nothing happens: run LizardKing with
  `LIZARDKING_LOG_LEVEL=info` and look for a `500` on `/lk/hls/…`. The message
  after *Transcode failed:* is ffmpeg's own.
- *"ffprobe is not installed"*: install ffmpeg (on Bazzite/Fedora Atomic:
  `brew install ffmpeg`, or in a distrobox).

## Picture but no sound, or sound but a black picture

The browser said it could decode something it can't, without reporting an
error (LizardKing switches to a transcode by itself when the browser *does*
report one). Check **Media Information**: if it says *Plays directly*, please
[open an issue](https://github.com/El-Iguana/lizardking_wapyt/issues) with
what it lists, so the format can be added to the rules. A menu item to force a
transcode is on the roadmap.

## Transcoding is slow or stutters

- Check which encoder Media Information names. Without an NVIDIA card it is
  libx264 on the CPU; 4K is scaled to 1080p, but very high frame rates can
  still be too much for a slow CPU.
- Only two transcodes run at once; a third makes the oldest idle one stop.

## An HDR film looks grey and washed out

- Open **Media Information** (**Ctrl+I**). A transcoded HDR film should say
  *HDR: yes, tone mapped to SDR*. If it says only *yes*, your ffmpeg was built
  without the `zscale` filter (libzimg): install a fuller build.
- Dolby Vision films with no HDR10 layer are not tone mapped yet.

## Subtitles don't appear

- Sidecar files must start with the video's name: `Film.mkv` takes
  `Film.srt` and `Film.en.srt`, not `film-subs.srt`.
- Image subtitles (PGS, VobSub) are in **Subtitles → Subtitle Track**, marked
  *(image)*, or reached with **V**; the **CC** button does not list them.
- Turn them on with **V**, **C** or the **CC** button.
