# The Editor

Open any playlist to get the editor: **your library on the left, the playlist on the right.**

![The editor](https://raw.githubusercontent.com/o51r15/StaticFree/main/assets/screenshots/editor.jpg)

Nothing changes in Plex until you press **Save to Plex** (Ctrl+S).

---

## The library pane

Pick a library, search it, or click through **artist → album** or **show → season**. The footer
chooses whether new items go **at the end** or **at the top** of the playlist.

## Adding

- Drag items onto the list, double-click them, or select several and press **Add**.
- Artists, albums, shows and seasons add all their tracks or episodes.
- **Suggestions** under the list offer items that fit: tracks that sound like the ones you have
  (Plex sonic analysis, needs Plex Pass), the next episodes of shows already in the playlist, or
  similar movies. Click **+** or drag one in.

![Suggestions for a TV playlist](https://raw.githubusercontent.com/o51r15/StaticFree/main/assets/screenshots/editor-tv.jpg)

## Reordering and removing

- Drag rows. With rows selected, **Top**, **Bottom** and **Remove** appear above the list; the Delete
  key removes them too.
- **Shuffle** mixes up the whole order.
- **Ctrl+Z** undoes, as many steps as you like, until you save.
- Right-click a row for **Move to top**, **Move to bottom**, **Add to another playlist…**,
  **Move to another playlist…** and **Remove**.
- **Group by show** (playlists with episodes) shows the list in sections by show and season.

## Sorting and keeping it sorted

Clicking a column header, or picking from the sort menu, only sorts what you **see**. Then:

- **Use this order** makes it the playlist's real order. Save to send it to Plex.
- **Keep it sorted** goes further: new items move into place by themselves within a few minutes,
  even when they were added from a Plex app. A notice at the top of the list says how it's sorted;
  press **Stop** there to turn it off.

## Saving, undo and history

- **Save to Plex** works out the fewest changes Plex needs and applies them.
- **Discard** throws away changes you haven't saved.
- Every save keeps the version before it. **Undo** appears right after saving.
- **⋯ → History** lists earlier versions, each with **Restore**.

## The ⋯ menu

| Item | What it does |
|---|---|
| Rename / description / cover | The playlist's title, description and poster |
| Refill from rules… | For a playlist saved from [smart rules](Smart-Playlists): runs the rules again |
| History | Earlier versions, each with **Restore** |
| Find duplicates | Lists repeated items. **Keep the first of each** or **Keep the best quality of each** removes the rest |
| Split into parts | Cuts a long playlist into several smaller ones |
| Progress mode | Takes out items as they're played. See [Automation](Automation#progress-mode) |
| Copy to… | Copies for yourself or other people. See [Copying Playlists](Copying-Playlists) |
| Export | m3u8, CSV or a StaticFree file. See [Export and Backup](Export-and-Backup) |
| Convert to regular playlist | For a Plex smart playlist: makes a regular copy you can rearrange |
| Delete playlist | Removes it from Plex. It can be restored from **Recently deleted** on the Playlists page |

**Playlists** in the editor's header jumps straight to another playlist.

## Smart playlists in the editor

A Plex smart playlist can't be rearranged, since Plex fills it from its rules. Press **Edit rules** to
change the rules, or **Make an editable copy** to get a regular playlist you can rearrange by hand.

A copy that [updates itself](Copying-Playlists) from another playlist says so at the top. Edit the
original instead: changes made to the copy are replaced the next time it updates.

A smart playlist whose library was removed shows a **Repair** box: point it at a library that exists.
