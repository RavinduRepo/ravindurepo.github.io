# omininote.com

Static site for [OminiNote](https://omininote.com), plus the collaboration relay
function in `api/`. Served by **Vercel** (`omininote.com`), built from this repo
(`package.json` + `vercel.json` make Vercel compile `api/collab.js` as a
function). The repo name is a leftover from when it ran on GitHub Pages.

**The site does not store notes or run sync.** It is a thin public front door:
marketing pages, legal text, and deep-link handoff pages that open the installed
app. All notebook data stays on devices + each user’s Google Drive.

## Pages

| Path | Purpose |
|------|---------|
| `/` | Landing |
| `/privacy` | Privacy policy |
| `/terms` | Terms of service |
| `/import?id=…` | Share-a-link handoff → open app |
| `/api/collab` | The collaboration relay (Vercel function, see `COLLAB_RELAY.md`) |
| `/collab?s=…&k=…&i=…` | Collab invite handoff → open app |
| `/link/…` | Internal item link handoff (`404.html` fallback) |
| `/.well-known/assetlinks.json` | Android App Links (release signing fingerprint) |

Deep-link pages try `omninote://…` so an installed app opens; otherwise they
show Download + **Open in OminiNote**.

## How sharing works (site role)

There are two kinds of share. **Neither sends notes through this site.**

### Share a link (a snapshot)

1. The owner picks "Share a link" and chooses how long it lasts (1 day, 7 days,
   30 days or never). The app packs the notebook, section or canvas into one
   `.omninote` file and uploads it to the owner's **own Google Drive**
   (`omininote/shared/`), readable by anyone with the link.
2. The link is `https://omininote.com/import?id=<driveFileId>`. This site only
   hands off to the installed app (`/import`).
3. The app downloads that file over plain HTTPS (no sign-in) and imports **its
   own separate copy**. Nothing is kept in sync afterwards.
4. The owner's app deletes the file from Drive when the expiry passes (the
   expiry is stored on the Drive file), or earlier from Settings → Shared
   links.

### Collaborate (live)

1. The owner invites someone by email. The app records the invite on the
   **relay** (`api/collab.js`, see `COLLAB_RELAY.md`) and shares a link
   `https://omininote.com/collab?s=<shareId>&k=<joinKey>&i=<ownerChannelId>&n=<name>`.
   Drive also emails the invitee, but that is only a notification.
2. **Nothing happens on the guest's side until they open the link in the app.**
   This site hands off to the app (`/collab`); the app joins through the relay
   (which assigns the role the owner set) and downloads the owner's files over
   plain HTTPS to build its own full copy of the notebook.
3. Every participant keeps their own copy, synced to **their own** Google
   Drive. Each one also marks their changed files readable by link and
   publishes a small "channel index" listing them (in `omininote/collab/`).
4. Apps poll the relay for who is in the share and where their channel files
   are (about every 4 seconds for the notebook that is open, about a minute
   for the others), download each other's changed files, and merge them with
   the app's normal merge rules. Nobody ever writes into anyone else's Drive.
5. View-only members get a copy too, but their app records and uploads
   nothing (enforced by the app, not the server).

The relay stores only: share id, member emails, roles, hashed secrets, and the
Drive file ids of published channels. **No note content.**

The website never sees notebook content, only the file id / share id in the
URL query string.

## Android App Links

`.well-known/assetlinks.json` carries the app's release signing fingerprint, so
`https://omininote.com/...` links open the installed app directly. To change
it (a new signing key), get the SHA-256 with:

```bash
keytool -list -v -keystore path/to/release.jks -alias <alias>
```

and put it (colon-separated hex, uppercase) in that file. Check it at
`https://omininote.com/.well-known/assetlinks.json`.
