# Export and Backup

StaticFree can save a playlist to a file for a music player, a spreadsheet or a later restore, and
can back up every playlist at once.

---

## Export one playlist

In the editor, **⋯ → Export…**, pick a format and press **Download**. Export uses the saved version:
save first to include your changes.

| Format | Use it for |
|---|---|
| **m3u8 (music players)** | MediaMonkey, MusicBee, foobar2000, phones, car stereos |
| **CSV (spreadsheets)** | One row per item: title, artist, album, show, season, episode, year, length, file, and IMDb/TMDB/TVDB ids |
| **StaticFree file (backup)** | Everything needed to rebuild the playlist later, on this server or another one, with [Import](Import) |

### File paths in an m3u8

Plex and your music player may see the same files under different paths. Choose:

- **As Plex sees them**: for a player on the same machine as Plex.
- **Relative to the library folder**: for a player that keeps the m3u8 next to the music.
- **Swap the start of each path**: for a player on another PC. For example
  `/data/music` → `M:\Music`, or `D:\Media\Music` → `M:\Music`.

To have a playlist written out automatically every time it changes, use the
[playlist files folder](Automation#playlist-files-folder) instead.

---

## Back up everything

On the Playlists page, **⋯ → Back up playlists** makes a zip of every playlist (as StaticFree files and
m3u8), for you or, as admin, for everyone on the server. It's built in the background and offered as a
download when ready. The zip is kept on the server for a day.

To restore, open [Import](Import) and add the files from the zip.

## Versions and Recently deleted

You don't need a backup to undo a mistake:

- Every save keeps the playlist's previous version: **⋯ → History → Restore** in the editor.
- Deleted playlists can be brought back from **⋯ → Recently deleted** on the Playlists page.

Both live in StaticFree's database, so back up the `/config` folder (or `%APPDATA%\StaticFree`) as
well. See [Configuration](Configuration#your-data).
