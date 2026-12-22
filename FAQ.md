# FAQ

### Is StaticFree made by Plex?

No. It's an independent project that works through Plex's API. Plex is a trademark of Plex, Inc.,
and StaticFree is not affiliated with or endorsed by Plex.

### Does it change my files or my libraries?

No. It only changes **playlists**. It never touches media files, metadata or libraries. Playlist files
are written only to the [playlist files folder](Automation#playlist-files-folder), and only for
playlists you choose to write out.

### Do I need Plex Pass?

Only for sonic suggestions ("sounds like") in the editor, which use Plex's sonic analysis.
Everything else works without it.

### Will the playlists show up in Plex apps?

Yes. They're ordinary Plex playlists, saved on your Plex server. **Folders** are the exception: they
exist only in StaticFree, and Plex apps show a flat list.

### What happens if I make a mistake?

Nothing reaches Plex until you **Save**. After saving, **Undo** appears, and **⋯ → History** has every
earlier version. Deleted playlists can be restored from **Recently deleted** on the Playlists page.

### Can the people I share my server with use it?

Yes, if you allow them under **Settings → Who can use StaticFree**. They sign in with Plex (or pick
their Plex Home profile and enter its PIN), and only see their own playlists. See
[Signing In and Access](Signing-In-and-Access).

### Why can't I copy a playlist to someone?

They don't have access to the library the items are in, so they'd get a playlist they can't play.
Share that library with them in Plex first. See [Copying Playlists](Copying-Playlists).

### Can it make a playlist from Spotify?

From a Spotify **export**: use Exportify, TuneMyMusic or Soundiiz to save the playlist as CSV, then
[import](Import) it. Songs are matched by artist and title against your own library, so only songs
you have are added.

### Why did my sorted playlist undo my dragging?

It's set to **Keep it sorted**, so the background job puts it back in order. Press **Stop** on the
notice in the editor to sort it by hand again.

### Why does a playlist keep losing items I've watched?

It's in **progress mode**. That's on purpose: play always starts at the next unwatched item. Use
**Reset** or **Turn off** on the editor's notice or the Automation page.

### Does it work with Jellyfin or Emby?

No, only Plex.

### Can I reach it from outside my home?

It's built for your own network, and it holds the Plex sign-in for your server. Use a VPN, or a
reverse proxy with HTTPS and its own authentication; don't port-forward it. See
[SECURITY.md](https://github.com/o51r15/StaticFree/blob/main/SECURITY.md).
