# Automation

StaticFree runs a few jobs in the background so playlists look after themselves. They're set up on the
**Automation** page *(admin)*: Playlists page **⋯ → Automation**, or **Settings → Background jobs**.

![The Automation page](https://raw.githubusercontent.com/o51r15/StaticFree/main/assets/screenshots/automation.jpg)

Everything these jobs change is listed under **Activity**.

---

## Playlist files folder

Keeps Plex playlists in step with `.m3u` / `.m3u8` files, for example from MediaMonkey, MusicBee or
foobar2000.

1. Type the folder and press **Save folder**. In Docker, mount it into the container first (for
   example to `/playlists`, see [Installation](Installation#the-playlists-folder)). If StaticFree can't find it,
   the page says so.
2. The files in the folder are listed. Pick whose playlists they're for with **For**.

Two directions:

- **Sync into Plex** links a file to a Plex playlist. **The file stays the master**: edit it in your
  player and Plex follows. Lines that can't be matched with confidence are left out and counted; use
  [Import](Import) to fix those by hand.
- **Write a playlist to the folder**: pick a playlist and press **Write it out**. It's saved there as
  m3u8 whenever it changes. **File paths in written playlists** works like
  [export](Export-and-Backup#file-paths-in-an-m3u8): as Plex sees them, relative to the library
  folder, or with the start of the path swapped (`/data/music` → `M:\Music`).

Each linked file shows its direction and status, with **↻** to sync now and **Stop** to unlink it.

## Progress mode

For a playlist you work through in order (a watch-through of a series, an audiobook-style list).
Turn it on from the playlist's **⋯ → Progress mode (hide watched)** in the editor.

StaticFree remembers the full list and takes items out of the Plex playlist as they're played, so
pressing play in Plex always starts at the next one. Only plays after you turn it on count.

- **Reset** puts everything back, to start over.
- **Turn off** puts everything back and stops.

The Automation page lists every playlist in progress mode, with how many items are left.

## Keep it sorted

Set from the editor (see [The Editor](The-Editor#sorting-and-keeping-it-sorted)). The background job
moves new items into place, even ones added from a Plex app.

## Playlist repair

When Sonarr, Radarr or Lidarr replace a file with a better version (or you replace one by hand), Plex
can drop it from every playlist. StaticFree notices and puts the new version back in the same spot.

- Items someone removed on purpose are never put back.
- **Check playlists of** chooses **Everyone** or **Only me**.
- **Check now** runs it straight away.
- It relies on Plex having matched the item (it uses Plex's own id for the song, episode or movie).
  Items Plex couldn't match can't be found again.

### Sonarr / Radarr / Lidarr webhook (optional)

Without it, repair runs on a schedule (hourly by default). With it, it runs right after each import.

1. Press **Copy** next to the webhook URL.
2. In Sonarr, Radarr or Lidarr: **Settings → Connect → + → Webhook**.
3. Paste the URL, method **POST**, tick **On Import** and **On Upgrade**, and save.

**New key** makes a new URL; the old one stops working.

## How often

Each job runs on its own timer, from 1 to 1440 minutes. **Run now** runs one straight away.

| Job | Default |
|---|---|
| Update synced copies of shared playlists | every 10 min |
| Sync playlist files in the folder | every 5 min |
| Hide watched items (progress mode) | every 5 min |
| Keep sorted playlists in order | every 5 min |
| Put back items lost when files were replaced | every 60 min |
