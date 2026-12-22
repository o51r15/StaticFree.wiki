# StaticFree

A playlist manager for your Plex server: sort a playlist and keep that order, move songs and episodes between playlists, build smart playlists from rules, import playlists from music apps and Spotify exports, and look after the playlists of everyone you share your server with.

The [README](https://github.com/o51r15/StaticFree) is the quick start. These pages are the reference.

- [Installation](Installation): Docker, Windows, running from source, image tags
- [Getting Started](Getting-Started): signing in, picking your server, a first edit
- [Signing In and Access](Signing-In-and-Access): who can use it, Plex Home profiles and PINs
- [Playlists Page](Playlists-Page): finding playlists, folders, merging, TV mixes
- [The Editor](The-Editor): adding, ordering, sorting, suggestions, saving, undo and history
- [Smart Playlists](Smart-Playlists): rules, limits and order, live or saved once
- [Import](Import): every format StaticFree reads, and how matching works
- [Export and Backup](Export-and-Backup): m3u8 for music players, CSV, JSON, backup zips
- [Copying Playlists](Copying-Playlists): copies for other people, kept updated
- [Automation](Automation): the playlist files folder, progress mode, keep sorted, playlist repair and the webhook
- [On a Phone](On-a-Phone): the phone layout
- [Configuration](Configuration): settings, environment variables and the data folder
- [Upgrading](Upgrading): what each release needs from you
- [FAQ](FAQ): common questions
- [Troubleshooting](Troubleshooting): start here when something isn't working

![The Playlists page](https://raw.githubusercontent.com/o51r15/StaticFree/main/assets/screenshots/playlists.jpg)

## What it does

StaticFree works through Plex's own API, so every playlist it makes is an ordinary Plex playlist that every Plex app plays. Nothing changes in Plex until you press Save, and every save keeps the version before it, so any change can be undone. Deleted playlists can be restored.

The editor has your library on the left and the playlist on the right. Sorting by a column only changes the view until you choose **Use this order**, or **Keep it sorted**, which puts new items in place by themselves, even ones added from a Plex app. Suggestions offer songs that sound like the ones you have (Plex's sonic analysis, with Plex Pass), the next episodes of shows in the playlist, or similar movies.

Smart playlists are built from rules and become either a real Plex smart playlist that updates itself or a regular playlist you can rearrange and refill from the rules later.

Import reads m3u and m3u8 files, an iTunes or Apple Music library, CSV exports of Spotify and YouTube playlists, pasted watch-order lists and playlists on another Plex server you own. Files are matched by path first and by artist and title after, and every match is shown before anything is saved.

As the server owner you can work on anyone's playlists and copy playlists to other people, with the copies kept up to date. Each copy only holds what that person's library access lets them play, so nobody gets a playlist that won't play. The people you allow can sign in themselves, Plex Home profiles with their PIN, and they only ever see their own playlists.

Background jobs keep playlists in step with a folder of m3u files, take watched items out of a playlist in progress mode so play starts at the next one, and put songs and episodes back after Sonarr, Radarr or Lidarr replace a file.

It runs in Docker on x86-64 and ARM64, or as a single Windows exe with a tray icon. See [Installation](Installation).

StaticFree is an independent project, not affiliated with or endorsed by Plex, Inc.
