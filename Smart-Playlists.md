# Smart Playlists

A smart playlist is built from **rules** instead of picked item by item, like smart playlists in
iTunes and Apple Music. Start one from **Playlists → New → Smart playlist (from rules)**.

![Building a smart playlist](https://raw.githubusercontent.com/o51r15/StaticFree/main/assets/screenshots/smart.jpg)

---

## Building one

1. Pick **TV episodes**, **Movies** or **Music**, and the library if you have more than one.
2. **+ Add rule** for each condition, for example:
   - *Genre is Rock*
   - *Plays is less than 3*
   - *Added in the last 2 months*
   - *Unwatched is yes*
   - a decade, or a star rating

   Each field gets the right kind of box: a list of genres to pick from, a number, a span of days,
   weeks or months, or yes/no.
3. Choose whether items must match **all** or **any** of the rules. With no rules, everything in
   the library matches.
4. Optionally tick **Limit to** a number of items, and pick an **Order** (random, most played,
   recently added and so on).

The **Preview** on the right updates as you go and says how many items match.

## Live or saved once

| | Keep it up to date | Save what matches now |
|---|---|---|
| What it makes | A real Plex smart playlist | A regular playlist |
| New matches | Appear on their own, in every Plex app | Only when you refill it |
| Rearrange by hand | No, Plex orders it | Yes |
| Change the rules later | **Edit rules** in the editor | **⋯ → Refill from rules…** in the editor |

Name it and press **Create playlist**.

## Changing the rules

Open the playlist and press **Edit rules** (live playlists) or **⋯ → Refill from rules…** (saved
ones). For a live playlist, Plex applies the new rules right away. A saved one is refilled with what
matches now, replacing its items.

## Tips

- A live smart playlist can't be rearranged. To hand-tune one, press **Make an editable copy** in
  the editor; the copy no longer follows the rules.
- **Edit rules** appears for smart playlists made in StaticFree. One made elsewhere still opens,
  and **Make an editable copy** works on it.
- If the library a smart playlist used is removed, the editor shows a **Repair** box to point it at
  another library.
- A smart playlist [copied](Copying-Playlists) to someone else is copied as its rules, so it fills
  from what they can see.
