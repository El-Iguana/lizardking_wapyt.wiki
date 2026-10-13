LizardKing decides, file by file, whether your browser can play it as it is.
If it can, the file is sent untouched; if not, ffmpeg turns it into something
the browser plays, while you watch. **Tools → Media Information** (**Ctrl+I**)
shows which, and why.

![Media Information for an HEVC film (the LizardKing poster film playing behind it): Transcoded, because of H.265 video and AC-3 audio, with the encoder, the file's details and its video stream](https://raw.githubusercontent.com/wiki/El-Iguana/lizardking_wapyt/images/media-information.png)

## Plays directly

| | |
|---|---|
| **Containers** | MP4, MOV, M4A, M4V, WebM, Ogg, MP3, FLAC, WAV, AAC; **MKV** in browsers that play Matroska (Chrome, Edge and other Chromium browsers do) |
| **Video** | H.264 (8-bit), VP8, VP9; **HEVC** and **AV1** where the browser decodes them |
| **Audio** | AAC, MP3, Opus, Vorbis, FLAC; PCM in WAV; AC-3 and E-AC-3 where the browser decodes them |

LizardKing asks what it can decode when it opens, so the same file may play
directly in one browser and be transcoded in another. The desktop app is
Electron's Chromium: it decodes what Chrome does (H.264, AAC, VP9, Opus, …, but
not HEVC), so it plays the same files directly.
If a file sent directly still fails to decode, LizardKing switches it to a
transcode by itself and carries on from the same moment.

## Transcoded

Everything else, for example:

- **HEVC / H.265** in browsers without it (most on Linux), and **10-bit
  H.264**, which plays as sound over a black picture on hardware decoders
- **AC-3, E-AC-3, DTS, TrueHD** sound. Chrome plays AC-3 in an MKV *silently*
  rather than failing, so LizardKing never sends it directly unless the
  browser says it can decode it
- **AVI, WMV, FLV, MPEG-2, VOB, RealMedia** and the like
- **WMA, APE, WavPack, ALAC, AIFF**
- Any file played with an **audio track other than its default**
- Any file while an **image subtitle** (PGS, VobSub) is switched on: it is
  drawn into the picture

### How

ffmpeg converts to H.264 video and AAC sound, delivered as HLS in
four-second pieces:

- **Surround stays surround**: a 5.1 track (AC-3, E-AC-3, DTS…) is kept as
  5.1, and 7.1 becomes 5.1. With stereo speakers or headphones your computer
  mixes it down, as it would for any 5.1 file. Stereo and mono tracks come
  out stereo.
- **HDR becomes SDR**: an HDR10 or HLG film is tone mapped, so its colours
  and brightness look right on an ordinary screen instead of grey and washed
  out. *Media Information* says *HDR: yes, tone mapped to SDR*.
- The **whole length is known at once**, so the seek bar is complete from the
  first second.
- Pieces are made as they are needed. **Jumping far ahead** restarts ffmpeg
  at that point: about a second, not a wait while it catches up.
- With an **NVIDIA graphics card**, ffmpeg's NVENC encoder is used (LizardKing
  checks once that it actually works); otherwise **libx264** on the CPU, which
  scales pictures above 1080p down to 1080p to keep up.
- At most **two** files are transcoded at once. A transcode left paused for two
  minutes is stopped and its pieces deleted; pressing play starts it again.
- Pieces live in `~/.cache/lizardking`, which is emptied when LizardKing starts
  and when it stops.

### Not yet

- **Copying** video that only needs a new container (H.264 in an AVI, say):
  it is re-encoded for now.
- **Dolby Vision** films with no HDR10 layer (profile 5, mostly from
  streaming services) are not tone mapped and keep their wrong colours.

These are on the [roadmap](https://github.com/El-Iguana/lizardking_wapyt/blob/main/ROADMAP.md).
