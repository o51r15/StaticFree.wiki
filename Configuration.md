# Configuration

Almost everything is set in the web interface and kept in StaticFree's database. There is no config
file to edit.

---

## Settings page *(admin)*

| Section | What's there |
|---|---|
| **Plex server** | The server StaticFree works with and the address it uses. **Change server** goes through the server picker again |
| **Who can use StaticFree** | Which people on your server may sign in. See [Signing In and Access](Signing-In-and-Access) |
| **Background jobs** | Links to the [Automation](Automation) page and the Activity log |
| **Appearance** | Switch light / dark. This browser remembers the choice |

The [Automation](Automation) page holds everything to do with background jobs: the playlist files
folder, progress mode, playlist repair, the webhook and how often each job runs.

---

## Environment variables

A few things are needed before the web interface starts, so they're environment variables:

| Variable | Default | What it does |
|---|---|---|
| `SF_PORT` | `8711` | The web port |
| `SF_HOST` | `0.0.0.0` in Docker, `127.0.0.1` otherwise | The address to listen on. Set `0.0.0.0` to reach the Windows exe from other devices |
| `SF_CONFIG_DIR` | see below | Where StaticFree keeps its data |
| `SF_LOG_LEVEL` | `INFO` | `DEBUG` writes much more detail to the log |
| `PUID` / `PGID` | `1000` | Docker only: the user and group StaticFree runs as, and that own `/config` |
| `TZ` | `Etc/UTC` | Docker only: the time zone for times in the log, for example `America/New_York` |

`/health` answers with `{"status": "ok", "version": "…"}`, which is the quickest way to see which
version is running.

---

## Your data

| Running as | Data folder |
|---|---|
| Docker | `/config` (mount it as a volume) |
| Windows exe | `%APPDATA%\StaticFree` |
| From source on Linux | `~/.config/staticfree` |
| From source on Windows | `%APPDATA%\StaticFree` |

`SF_CONFIG_DIR` overrides all of these. Inside the folder:

| Path | Contents |
|---|---|
| `staticfree.db` | Settings, your Plex sign-in, every saved version of every playlist, Recently deleted, background jobs and the activity log |
| `logs/staticfree.log` | The log, rotated at 2 MB with five old copies kept |
| `exports/` | Backup zips waiting to be downloaded. Deleted after a day |

**Keep the database private**: it holds the Plex sign-in for your server.

### Backing up

Stop StaticFree and copy `staticfree.db` (and the `-wal` and `-shm` files next to it, if there are
any). To restore, stop StaticFree and put the copy back.

For playlists alone, **⋯ → Back up playlists** on the Playlists page downloads a zip that
[Import](Import) can read. See [Export and Backup](Export-and-Backup).
