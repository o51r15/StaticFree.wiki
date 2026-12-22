# Copying Playlists

A playlist in Plex belongs to one person. **Copy to…** gives other people their own copy, and can keep
those copies in step with the original.

---

## Making copies

In the editor, **⋯ → Copy to…**. As admin you get a window listing everyone on the server:

- Tick **Me** for a second copy in the same account.
- Tick anyone else (Home users and friends) for a copy in their playlists.
- Leave **Keep the copies updated when this one changes** on to have every copy follow the original.
- Press **Make a copy** (or **Make N copies**).

Other people (not the admin) get a second copy in their own account straight away; there's no one
else to pick.

## Only what each person can see

Plex only lets someone play items from libraries shared with them, so a playlist of items they can't
see is a dead playlist. StaticFree checks first, and the window shows what each person can see:

- **Greyed out**: they have no access to the library the items are in. Share it with them in Plex
  (plex.tv → Settings → Manage Library Access), then reopen the window.
- **Part of it**: they get just the items they can play, and the window says how many.

StaticFree never leaves anyone an empty playlist. If a person later loses access, their copy is left
alone and the window says why.

A **smart playlist** is copied as its rules, so each copy fills itself from that person's own
libraries and keeps itself current.

## Copies kept updated

With **Keep the copies updated** on, every copy follows the original. Changes are checked every 10
minutes by default (see [Automation](Automation#how-often)).

- Edits made to a copy are replaced at the next update. The copy says so at the top of the editor,
  so edit the original instead.
- The Copy to… window lists the copies being kept updated, each with its status (up to date, problem,
  deleted) and buttons:
  - **↻** updates it now
  - **Stop** stops updating it; the copy stays
  - **🗑** stops updating it and deletes the copy
- Cards on the Playlists page show "N copies kept updated" on an original and "Updates from …" on a
  copy.
