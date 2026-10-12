## Open File (Ctrl+O)

![The Open Media dialog over the LizardKing poster film: buttons for Home, Videos, Music, Downloads, Desktop and Network (DLNA), a path field, and a folder's films, subtitles and music](https://raw.githubusercontent.com/wiki/El-Iguana/lizardking_wapyt/images/open-dialog.png)

The dialog browses the computer LizardKing runs on:

- **Places** along the top: your home folder, Videos, Music, Downloads,
  Desktop, and drives mounted under `/run/media`, `/media` and `/mnt`.
- **The path field**: type or paste a folder and press **Enter**. **↑ Up**
  goes to the parent folder.
- **The list** shows folders and media (video, audio, subtitles, playlists).
  Tick **Show all files** to see everything. **Filter** narrows it as you type.

Then:

| To | Do |
|---|---|
| Play one file | Double-click it |
| Open a folder | Double-click it |
| Play several files | Select them (Ctrl/Shift+click) and press **Play** |
| Add to what is playing instead | Select and press **Enqueue** |
| Play the whole folder you are in | Press **Play** with nothing selected |

**Include subfolders** decides whether a folder brings the media in its
subfolders too. Files are queued in natural order: *Episode 2* before
*Episode 10*.

LizardKing opens the dialog where you last were.

## Open Folder (Ctrl+F)

The same dialog showing folders only: pick one and press **Play Folder** (or
**Enqueue**). An album or a season in one go.

## Playlists

Pick an `.m3u` or `.m3u8` file in Open File and its entries are queued.
Playlists from VLC, mpv, foobar2000 and others work: relative paths,
`file://` addresses and web addresses are all understood. To save one, see
[Playlists and Resume](Playlists-and-Resume).

## Open Media Server (Ctrl+D)

If a NAS or another computer shares media over **DLNA / UPnP** (MiniDLNA,
Plex, Jellyfin, Serviio, a router's media server…), choose **Media → Open Media
Server (DLNA)** (**Ctrl+D**), or **Network (DLNA)** in the places of **Open
File**. The first time, LizardKing searches the network for a couple
of seconds and lists the servers it finds; open one and browse its folders the
way it organises them (Music → Album, Artist, Genre; Video → All Video,
Recently Added; Browse Folders for the folders on disk). The path field shows
where you are, as *NAS › Video › Recently Added*; type a folder on your disk
there to go back to your files.

- **Servers are remembered.** After the first time, *Open Media Server* opens
  at once, in the server folder you were last in (**↑ Up** leads back to the
  list of servers, as does **Network (DLNA)**). A server that is switched off
  is left out of the list and comes back when it is on again; a server new to
  your network appears the next time you look at the list.
- Double-click a film or track to play it; select several, or none for the
  whole folder, and **Play** or **Enqueue**. Albums keep the server's track
  order, and each title shows the artist and album the server knows.
- Media from a server plays exactly like a local file: what the player can
  decode streams as it is, everything else (HEVC, E-AC-3, DTS…) is
  [transcoded](Formats-and-Transcoding) while you watch, with seeking anywhere,
  subtitles inside the file, audio track choice, resume and Recent.
- **Video thumbnails**: each film shows a frame from about a tenth of the way
  in, made the first time you see it and remembered after that, so a folder
  opens with its pictures straight away the next time.
- **Album art**: music shows its cover large in the player. A file's own
  embedded cover comes first; a track without one shows the art the server has
  for it, or for its album; with none at all, the LizardKing poster.
- **Show all files** also lists pictures (which LizardKing does not open).

Nothing is needed on the server's side beyond having DLNA turned on. Your
computer's firewall has to let the server's answers in (they come back to the
port LizardKing searched from); the servers must be on the same network.

## Open Network Stream (Ctrl+N)

An `http://` or `https://` address of a file or an HLS stream (`.m3u8`) that
the browser can play. These play directly; streams that need ffmpeg (RTSP,
RTMP, formats the browser can't decode) are on the
[roadmap](https://github.com/El-Iguana/lizardking_wapyt/blob/main/ROADMAP.md).

## Open Recent

**Media → Open Recent** lists the last files you played, newest first.
Choosing one plays it from where you stopped. **Clear Recent** empties the list.

## From the command line

```bash
uv run python service.py film.mkv "Season 1/" party.m3u8
```

Files, folders and playlists named when LizardKing starts are queued as soon as
the page opens.
