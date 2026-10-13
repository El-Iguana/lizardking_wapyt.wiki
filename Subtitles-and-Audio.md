## Subtitles

LizardKing finds subtitles in two places and offers them in the **CC** menu
in the bar and in **Subtitles → Subtitle Track**:

- **Files beside the video** whose names start with the video's name:
  `Film.srt`, `Film.en.srt`, `Film.English.ass`, `Film.fr.forced.srt`. SubRip,
  ASS/SSA and WebVTT. The language and *forced* / *SDH* come from the name.
- **Text subtitles inside the file**: SubRip, ASS, and MP4's mov_text, with the
  language and title the file gives them.

Forced subtitle tracks inside a file are switched on by themselves. **V** steps through the tracks
and back to off; **C** turns subtitles on and off.

### Image subtitles (Blu-ray PGS, DVD VobSub)

Blu-ray and DVD rips often carry their subtitles as pictures, not text. They
are in **Subtitles → Subtitle Track** after the text tracks, marked *(image)*,
and **V** steps to them too. (The **CC** button in the bar lists text tracks
only.)

A browser cannot show these, so LizardKing draws the one you choose into the
picture, which means the film is [transcoded](Formats-and-Transcoding) while
it shows: playback carries on from the same moment after a second or two, and
goes back to playing directly when you turn it off. Captions keep their shape
and stay inside the picture on films with black bars cut off.

- After jumping into the middle of a caption, that one may not appear; the
  next one does.
- Image subtitles in separate files (`.sup`, `.sub` / `.idx`) are not read
  yet, and forced image tracks are not switched on by themselves.

## Audio tracks

**Audio → Audio Track** lists every audio track in the file with its language,
title and channels (*Main (AC3 5.1)*); **B** steps to the next one.

Browsers only play a file's *default* track, so choosing another one switches
the file to a transcode of that track. Playback carries on from the same
moment, after a second or two.

## Volume

The slider in the bar, **↑/↓**, **M** to mute, or the **Audio** menu.
LizardKing remembers the volume and mute.
