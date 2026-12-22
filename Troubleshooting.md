# Troubleshooting

First stops for any problem:

- **Activity** *(admin)* lists every change StaticFree made and every background job, with errors in
  plain language.
- The log: `logs/staticfree.log` in the [data folder](Configuration#your-data), or
  `docker logs staticfree`. Set `SF_LOG_LEVEL=DEBUG` and restart for more detail.

---

## The page doesn't open

- **Docker:** check the container is running (`docker ps`) and the port is published (`-p 8711:8711`).
  `docker logs staticfree` should end with a `StaticFree <version> listening` line.
- **Windows exe from another device:** it only listens on its own computer. Set `SF_HOST=0.0.0.0`,
  restart it, and allow it through Windows Firewall. See [Installation](Installation#windows).
- **Another program has port 8711:** set `SF_PORT` to another port.

## The Plex sign-in window doesn't open

Your browser blocked the pop-up. Allow pop-ups for StaticFree's address, or press **Open it again**
under the button while it says *Waiting for Plex…*.

If it still won't work, expand **Sign in with a Plex token instead** on the sign-in page.

## StaticFree can't reach Plex

StaticFree saves the server address that worked at setup. If your server's address changed, go to
**Settings → Plex server → Change server** to pick it again. In Docker, the container must be able
to reach Plex: if Plex runs on the same machine, make sure the address StaticFree picked isn't
`127.0.0.1` inside the container.

## Someone can't sign in

- They must be allowed under **Settings → Who can use StaticFree**.
- Plex Home profiles appear on the sign-in page only once allowed.
- Five wrong PINs lock a profile for five minutes.

## Someone is greyed out in Copy to…

They don't have access to the library the items are in. Share that library with them in Plex
(plex.tv → Settings → Manage Library Access), then reopen the window.

## Imported songs aren't found

- m3u files are matched by path first. If they were made on another computer, the paths won't line up
  and matching falls back to artist and title, which needs the tags to agree with Plex.
- Use **Change** on a row to find the right item, or leave it out.
- Songs that aren't in your library can't be added.

## The playlist files folder says the folder can't be found

In Docker, the folder has to be mounted into the container (for example to `/playlists`) and you
type the path **inside** the container. The user set by `PUID` needs permission to read it, and to
write it for playlists you write out.

## Playlist repair didn't put an item back

Repair works from Plex's own id for the item. If Plex couldn't match the new file (it shows as
unmatched in Plex), it can't be found again. Fix the match in Plex, then press **Check now** on the
Automation page. Items someone removed on purpose are never put back.

## My changes to a copy disappeared

The copy is kept updated from another playlist, and updates replace edits made to it. Edit the
original, or stop updating the copy from the original's **⋯ → Copy to…** window.

## Reporting a problem

Still stuck? **Help → Report a problem** *(admin)* is the quickest way to get it looked at.

1. Say what went wrong, roughly when, and which playlist if it's about one.
2. Press **Put the report together**. It takes a few seconds: StaticFree checks that the Plex server
   is answering and how StaticFree reaches it, and gathers the libraries and people on the server,
   background jobs with a problem, failed jobs and errors from the last two days, the activity log,
   the settings in use, the log file, your browser's name, and what it knows about the playlist you
   named, in anyone's playlists.
3. Read the summary. **Send it** files the full report privately with the maintainer under a report
   ID (like `R-K7QM`). While **Open a public GitHub issue** is ticked (the default), it also opens an
   [issue](https://github.com/o51r15/StaticFree/issues) with the summary only, so you can follow it;
   untick it and nothing is posted publicly. **Download instead** saves the zip so you can look at it
   or attach it yourself.

What's never in a report: Plex tokens, PINs, the webhook key and the app's secret key, which are
removed wherever they appear, and public IP addresses, which say where a server is, are replaced
with `public-address`. Tick **Hide playlist titles, people's names and file paths** to swap them for
placeholders (`title-3`, `person-1`, `folder-2`); the structure stays so the problem can still be
followed.

Each install has a random install ID (`I-…`, shown on the page) that only links your reports
together. Reports you've sent are listed at the bottom of the Help page with their issue links.
Quote the report ID if you follow up.

You can also [open an issue](https://github.com/o51r15/StaticFree/issues) by hand with what you did,
what you expected, and the lines from the log around the time it happened. Remove your Plex token if
it appears anywhere.
