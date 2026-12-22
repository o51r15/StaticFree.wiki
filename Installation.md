# Installation

StaticFree is one small web app. It needs to reach your Plex server and plex.tv, and it should stay on your own network: it holds the Plex sign-in for your server.

## Docker Compose

```bash
# 1. Get the compose file
mkdir -p ~/staticfree
curl -o ~/staticfree/docker-compose.yml \
  https://raw.githubusercontent.com/o51r15/StaticFree/main/docker-compose.yml

# 2. Set PUID and PGID to your own ids (id -u, id -g) and TZ to your
#    time zone in docker-compose.yml, then start it
cd ~/staticfree
docker compose up -d
```

Open `http://your-server:8711` and press **Sign in with Plex** with the account that owns your Plex server. The first account to sign in becomes the admin. There is no config file to prepare: everything else is set in the app and kept in `./config`.

To update: `docker compose pull && docker compose up -d`. Before updating across releases, check [Upgrading](Upgrading).

The compose file:

```yaml
services:
  staticfree:
    image: ghcr.io/o51r15/staticfree:latest   # or pin a version, e.g. :1.7.0
    container_name: staticfree
    restart: unless-stopped
    ports:
      - "8711:8711"
    environment:
      - PUID=1000              # your user id (id -u)
      - PGID=1000              # your group id (id -g)
      - TZ=America/New_York    # your time zone
    volumes:
      - ./config:/config       # settings, your Plex sign-in, playlist history
      # - ./playlists:/playlists   # optional, see "The playlists folder" below
```

The container starts as root only long enough to give `/config` to `PUID:PGID`, then runs as that user. `/health` answers with the version, and the image's health check calls it every 30 seconds.

### The playlists folder

Only needed for the [playlist files folder](Automation#playlist-files-folder): mount the folder your music player saves its m3u files to at `/playlists`. It's left as it is, so the `PUID` user needs to be able to read it, and write to it if you write playlists out.

## Windows

No Docker? Each release has a single-file `StaticFree-<version>-windows.exe` attached. Run it: your browser opens to StaticFree and an icon appears in the tray. Settings and data are kept in `%APPDATA%\StaticFree`. It only listens on the computer it runs on until you set `SF_HOST=0.0.0.0`. [windows/README.md](https://github.com/o51r15/StaticFree/blob/main/windows/README.md) has the details.

## From source

```bash
git clone https://github.com/o51r15/StaticFree.git && cd StaticFree
python -m venv .venv
.venv/bin/pip install -e .          # .venv\Scripts\pip on Windows
.venv/bin/python -m staticfree
```

Python 3.12 or later. From source it listens on `127.0.0.1:8711` and keeps its data in `~/.config/staticfree` (Linux) or `%APPDATA%\StaticFree` (Windows). [Configuration](Configuration) covers changing either.

Run one process. The scheduler that runs the background jobs lives in it, so a second process would run every job twice.

## Docker images

| Tag | Built | Changes? |
|---|---|---|
| `ghcr.io/o51r15/staticfree:dev` | On every push to `main` | Yes, follows the latest commit |
| `ghcr.io/o51r15/staticfree:latest` | On tagged releases | Yes, follows the newest release |
| `ghcr.io/o51r15/staticfree:1.7` | On tagged releases | Yes, follows the newest 1.7.x |
| `ghcr.io/o51r15/staticfree:1.7.0` | For that release | No. Pin to this |

Image tags have no `v` in front, even though git tags do: `git tag v1.7.0` builds `:1.7.0`. `:dev` is where changes land first and can break.

Every tag is built for `linux/amd64` and `linux/arm64`, so the same image name works on an x86 server, a Raspberry Pi 4 or 5, an Apple silicon Mac, or an ARM NAS. Docker picks the right one.

To build the image yourself: `docker build -t staticfree .` in a checkout, then use `image: staticfree` in the compose file.
