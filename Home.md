<p align="center"><img src="https://raw.githubusercontent.com/wiki/El-Iguana/lizardking_wapyt/images/lizardking-brand.jpg" alt="LizardKing: an iguana in a fez and a white shirt, singing into a vintage microphone" width="280"></p>

**LizardKing** is a local media player in the browser, in the spirit of VLC.
Open any file on your disk and it plays. What the browser can decode is served
as it is; everything else (HEVC, ten-bit video, AC-3, DTS, WMA, AVI, …) is
transcoded on the fly by ffmpeg, with the full length shown and seeking
anywhere.

![LizardKing playing a transcoded HEVC film with its embedded English subtitles, a playlist of two films and an album beside it](https://raw.githubusercontent.com/wiki/El-Iguana/lizardking_wapyt/images/lizardking.png)

It is built on [pyTincture](https://github.com/pytincture/pytincture): the
page is Python running in your browser (Pyodide), using the
[wapyt](https://github.com/WAwesome-AI/wa_pytincture_widgetset) widgets, and
the server is Python too. Named for Jim Morrison (*"I am the Lizard King. I can
do anything."*) and for El Iguana.

## Start here

| I want to… | Read |
|---|---|
| Install it and start it | [Installing](Installing) |
| Open files, folders, playlists or a stream | [Opening Media](Opening-Media) |
| Control playback: speed, loops, snapshots, fit and zoom | [Playing](Playing) |
| Pick subtitles or another audio track | [Subtitles and Audio](Subtitles-and-Audio) |
| Keep a playlist, find recent files, resume where I stopped | [Playlists and Resume](Playlists-and-Resume) |
| Learn the keys | [Keyboard Shortcuts](Keyboard-Shortcuts) |
| Know what plays directly and what is transcoded | [Formats and Transcoding](Formats-and-Transcoding) |
| Change the port, the encoder, where things are kept | [Settings](Settings) |
| Know what it protects and how | [Security](Security) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Work on LizardKing itself | [Development](Development) |

## At a glance

- Plays **anything ffmpeg reads**, from your own disk, with nothing to import first
- **Direct** when the browser can, **transcoded** when it can't (your NVIDIA
  card's encoder if you have one), and *Media Information* tells you which and why
- **Subtitles** beside the file or inside it; **audio tracks** switch mid-film
- **Playlist** panel, saved as M3U; **recent files**; **resume** where you stopped
- Speed, jump to time, next frame, **A→B loop**, **snapshot**, fit and zoom
- VLC's keyboard shortcuts where they fit
- Runs on **your machine only** (127.0.0.1), behind an access key
