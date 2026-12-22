# Upgrading

What each release needs from you. Updating itself is the same every time:

- **Docker:** `docker compose pull && docker compose up -d`. Your data is in `/config` and is kept.
- **Windows:** quit StaticFree from the tray, start the new exe. Data is in `%APPDATA%\StaticFree`, not next to the exe.
- **Source:** `git pull`, then `pip install -e .` again.

Database changes are applied on start; there is no separate migration step. Each release's notes are on the [releases page](https://github.com/o51r15/StaticFree/releases).

## 1.7.0

The first public release. Nothing to do.

Installs from before it was public, under its earlier names Plex Manager and Plex List, carry over on first start: the old data folder and database are renamed to `StaticFree` and `staticfree.db`, and the old `PL_*` / `PM_*` environment variables still work. With Docker, point the new container at the same `/config` folder.
