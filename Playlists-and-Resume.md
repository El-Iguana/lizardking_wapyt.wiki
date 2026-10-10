## The playlist panel

The panel on the right is what will play: the current item has a ▶, and the
others show their kind. Each shows its duration once it has been opened, and
the header shows how many items there are and their known total time.

- **Double-click** an item to play it.
- **×** on an item removes it.
- **Filter** narrows the list as you type.
- **Clear** empties it.

**View → Playlist** or **Ctrl+L** hides and shows the panel; LizardKing
remembers which.

Opening a folder of hundreds of files is instant: each file is examined only
when it is about to play.

## Saving a playlist

**Save** in the panel, **Media → Save Playlist…** or **Ctrl+Y**. Type where to
save it (`.m3u8` is added if you leave the extension off). It is an extended
M3U with full paths and titles, which VLC, mpv and LizardKing all read back
(**Open File** an `.m3u8` to load it).

## Recent files

**Media → Open Recent**: the last 30 files you played, newest first.

## Resume where you left off

LizardKing remembers where you stopped in each file, and opening it again
starts there, with a note at the top right:

> Resumed at 42:17 · **Start over** · ×

**Start over** goes back to the beginning.

A position is remembered every few seconds, when you pause, and when you
switch to something else. To keep the list useful it is only remembered
after the first 15 seconds and before the last 20 seconds (and 3%): a quick
look doesn't leave a resume point, and finishing a film (the credits) clears
it.

**View → Resume Where I Left Off** turns resuming off.
