# Import

**Import** on the Playlists page turns a playlist from somewhere else into a Plex playlist. You see what
was found before anything is saved.

![The Import page](https://raw.githubusercontent.com/o51r15/StaticFree/main/assets/screenshots/import.jpg)

---

## What it reads

### Playlist files

One or many files at once (`.m3u`, `.m3u8`, `.csv`, `.tsv`, `.txt`, `.json`, `.xml`):

| Source | How |
|---|---|
| MediaMonkey, MusicBee, foobar2000, Winamp | Save or export the playlist as m3u or m3u8 |
| iTunes / Apple Music, whole library | File → Library → Export Library. Each playlist in it is matched separately; built-in lists like Music are skipped |
| iTunes / Apple Music, one playlist | File → Library → Export Playlist, as XML or text |
| Spotify | Export with Exportify, TuneMyMusic or Soundiiz to CSV |
| YouTube Music | Export with TuneMyMusic or Soundiiz to CSV |
| StaticFree | A JSON export or the files inside a backup zip |

Files are matched by **file path** first. Where the paths don't line up (a playlist made on another
computer, or a CSV with no paths), songs are matched by **artist and title** against your library.

### Paste a list

One item per line, in a mix of forms:

```
Arrow S01E01
DS9 5 8
Star Trek: First Contact (1996)
tt0092455
Artist,Title
```

Good for watch orders from websites and forum posts. Shows can be named by a nickname: if a show is
named differently in the list ("DS9"), pick the matching show once and every line with that name is
matched.

### From another Plex server *(admin)*

A playlist from another Plex server you own, matched against this one.

## Checking the matches

Each line is shown as **matched**, **to check** or **not found**, with filter chips to see just one
kind.

- **OK** accepts a *to check* match.
- **Change** searches your library for the right item.
- **×** leaves the line out.
- **Match again** re-runs matching after a change.

Then choose to make a **new playlist** (give it a name) or add to an **existing** one, and save. With
several playlists in one import, **Create all as new playlists** does them all at once.

## Tips

- Lines that can't be matched are listed, not silently dropped.
- For a playlist **file** that should stay the master (you keep editing it in your music player),
  use the [playlist files folder](Automation#playlist-files-folder) instead of a one-off import.
