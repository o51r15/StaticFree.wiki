# Signing In and Access

StaticFree uses Plex for sign-in. It has no accounts or passwords of its own.

![The sign-in page](https://raw.githubusercontent.com/o51r15/StaticFree/main/assets/screenshots/sign-in.jpg)

---

## Who can sign in

- **The server owner** always can. The first account to sign in is the admin.
- **Anyone the owner allows** under **Settings → Who can use StaticFree**. Everyone else is turned
  away at sign-in, even with a valid Plex account.

What people can do:

| | Admin (owner) | Everyone else |
|---|---|---|
| Their own playlists | Yes | Yes |
| Other people's playlists | Yes, through the **Mine / …** menu | No |
| Copy to other people | Yes | Only a second copy for themselves |
| Automation, Activity, Settings | Yes | No |

---

## People with their own Plex account

Friends and Home users who have their own Plex login press **Sign in with Plex**, the same as you.

## Plex Home profiles (managed accounts)

Managed accounts have no Plex login, so they can't use **Sign in with Plex**. Once you allow one, its
profile picture appears on StaticFree's sign-in page: they click their profile and type their Plex
Home PIN. StaticFree checks the PIN with Plex.

- **Set a PIN for every profile you allow** (in Plex: Settings → Plex Home). A profile without a PIN
  can be opened by anyone who can reach StaticFree. The Settings page warns about allowed profiles
  without one.
- Five wrong PINs lock that profile for five minutes.

---

## Signing out

Your account and **Sign out** are at the right of the top bar. Someone you remove from **Who can use
StaticFree** can't sign in again.

## Sign in with a token

Under the **Sign in with Plex** button, **Sign in with a Plex token instead** takes a Plex token
directly. It's meant for setups where the Plex sign-in window can't open. The account rules above
still apply.

## Reaching StaticFree from outside your home

StaticFree is built for your own network. If you put it behind a reverse proxy to reach it from
outside, use HTTPS, and remember that allowed Plex Home profiles without a PIN would be open to anyone
who finds the address.
