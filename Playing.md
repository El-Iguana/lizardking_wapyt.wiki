The bar under the picture has the usual controls: previous, play/pause, next,
the time and seek bar, volume, shuffle, repeat, subtitles and full screen.
Everything is also in the menus and on the keyboard
([Keyboard Shortcuts](Keyboard-Shortcuts)).

Messages such as *Speed 1.5×* or *Looping 1:20 – 1:35* appear briefly at the
top left of the picture.

## Moving around

- **Seek**: click or drag the bar; **←/→** for 5 seconds, **J/L** for 10.
- **Jump to Time** (**Ctrl+T**): type `1:23:45`, `83:45`, `5025` or `1h23m45s`.
- **Next Frame** (**E**): pauses and steps one frame forward.
- **Previous / Next** (**P/N**): Previous within the first 3 seconds of an
  item goes to the one before; later, back to its start.

Seeking works the same in transcoded files: the whole length is there from
the start, and a jump far ahead takes about a second while ffmpeg restarts at
that point ([Formats and Transcoding](Formats-and-Transcoding)).

## Speed

**Playback → Speed**, or **]** / **+** faster, **[** / **-** slower, **=**
back to normal: 0.25× to 4×. The pitch of the sound stays natural.

## A→B loop

Repeats a stretch, for learning a riff or a line of dialogue:

1. **Shift+L** at the start (A).
2. **Shift+L** at the end (B). Playback jumps back to A and loops.
3. **Shift+L** again to stop looping.

**Playback → A→B Loop** does the same and shows the current A and B. The loop
ends when the item changes.

## Snapshot

**Shift+S** (or **Video → Take Snapshot**) saves the current frame, at the
video's full resolution, as a PNG in your browser's downloads, named after the
title and the time: `Film 1-23-45.png`.

## Fit and zoom

- **Fit** (**A** cycles; **Video → Fit**): *Best Fit* shows the whole picture,
  *Crop to Fill* fills the window and trims the edges, *Stretch* fills it and
  distorts.
- **Zoom** (**Z** cycles; **Video → Zoom**): 1×, 1.25×, 1.5×, 2×.

## Full screen

**F**, a double-click on the picture, or the button in the bar. **Esc** leaves.

## Repeat and shuffle

The buttons in the bar, or **Playback → Repeat / Shuffle**. Shuffle starts on
a random item and plays every item once before any repeats. Set from the
**Playback** menu, they are remembered for next time.

## Music

Audio files show their **cover art** large in the player, with the title and
artist beneath, and are titled from their tags (*Song 2 — The Doors — Album*),
so an album plays like one. The cover is the one embedded in the file; music
from a [media server](Opening-Media#open-media-server-ctrld) without one shows
the album art the server has. With no cover anywhere, the Lizard King himself
takes the stage.

![LizardKing playing an album with no cover art: the LizardKing poster fills the player, with the track title and artist beneath it and the album's five tracks in the playlist](https://raw.githubusercontent.com/wiki/El-Iguana/lizardking_wapyt/images/lizardking-music.png)

## Dark and light

**View → Dark / Light**. Dark is the default.
