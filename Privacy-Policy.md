# Privacy policy

**Effective date:** December 21, 2026

This policy explains what KHost Cue does with your information. [Privacy & network](Privacy-and-Network) is the companion page: it lists every outside service, permission and request in detail, verified against the app's code. This page is the plain-language commitment; that page is the receipts.

You can reach this page from inside the app: **header menu → About → Privacy policy**. It opens in your browser rather than in the app, since the policy lives here in the wiki.

## The short version

**KHost Cue collects nothing about you.** There is no account, no login, no server run by this app, and no analytics, crash reporting or telemetry of any kind. Your song list, ratings, performance history, venues, singers and settings are stored on your phone and are never uploaded anywhere by this app.

The only information that ever leaves your device is the text of a song's **title and artist**, sent to third-party music services when you use a feature that looks something up — and only then. Every one of those features can be switched off.

There is nothing for us to sell, share, or hand over, because we never receive it.

## Who this policy is from

KHost Cue is a free, open-source app published as part of the [KHost](https://github.com/riddlemd/KHost) project. "We" below means the people who publish that app; "you" means the person using it.

Because the app has no server and no account system, we have no database of users and no way to identify you. Nothing in this policy is a promise to protect data we hold — it is a statement that we do not hold any.

## What we collect

**Nothing.** We do not collect, receive, store, or have access to:

- your name, email address, phone number, or any account identifier
- your device ID, advertising ID, or IP address
- your song list, ratings, notes, performance history, venues, or singers
- your location
- how you use the app, which screens you open, or whether it crashed

The app contains no analytics SDK, no crash reporter, no advertising, and no tracking of any kind.

## What is stored on your device

Everything you put into KHost Cue stays in the app's own private storage on your phone:

- **My Songs** — titles, artists, notes, genres, tags, years, ratings, favorites and status
- **Performance history** — each logged sing, its date, how it went, its note and its venue
- **Tonight's set list** — the order and what's checked off
- **Singers** — names, colors and glyphs (a local profile picker, not an account)
- **Venues** — names, notes, songbook IDs, and any location you save on a venue
- **Settings** — every toggle you've set
- **Caches** — local copies of lyrics and album art the app has already looked up

This data is yours. It is not synced, backed up to us, or transmitted off the device by the app. It is stored in plain (unencrypted) form inside your phone's normal app sandbox, which keeps other apps out — see [Privacy & network](Privacy-and-Network) for what that does and doesn't protect against.

## What is sent to third parties

When you use a feature that looks something up online, the app contacts a third-party service directly. These are keyless public services — no account or API key is involved, and nothing identifying you is attached.

| What you do | What is sent, and to whom |
|---|---|
| Add or open a song with auto-fill or album art on | The song's **title and artist** as free text, to Apple's iTunes search, and to Deezer if iTunes has no cover or no suggestion. If neither has a cover (or Deezer can't be reached), also to MusicBrainz, and the matching album's ID to the Cover Art Archive |
| Type a song title on the Add-a-song form with song search on | What you've typed in the **title and artist** fields, as you type, to Deezer's search, or to Apple's iTunes search when Deezer can't be reached |
| Tap the lyrics button on a song | The song's **title and artist**, to LRCLIB |
| Paste a playlist link in Import & Export | Only the **playlist ID** from the link you pasted, to Spotify or YouTube Music. Your own song list is never sent |
| Leave update notifications on | A plain request to GitHub for the list of published releases. **Nothing** about you or your device is sent |
| Tap a "Find on YouTube / Spotify / KaraFun" button | Nothing is fetched by the app — it hands the search to your browser or the matching app to open |

These services are operated by their own companies under their own privacy policies, and we have no control over or insight into what they log about the requests they receive. Every feature above can be turned off individually in **Settings**; with all of them off the app makes no outside requests at all. [Privacy & network](Privacy-and-Network) has the full table of toggles.

## Location and camera

- **Location** is read only while the app is open, only when venue auto-detect is switched on, and only when you have saved a location on at least one venue. It is used on the device to work out which of *your own* saved venues is nearest. **It is never sent anywhere** — not to us, not to anyone.
- **The camera** is used only when you tap the button to scan a venue's songbook QR code. The image is decoded on the device and discarded; no photo is saved or uploaded. Every field that can be filled by a scan can also be typed or pasted, so you can decline the permission and lose nothing.

The app never requests microphone, contacts, photo-library or Bluetooth access.

## Children's privacy

KHost Cue is not directed at children, but it collects no personal information from anyone of any age, so there is nothing to knowingly or unknowingly collect from a child. If a child uses the app, their song list stays on the device exactly as any other user's would.

## Deleting your data

Because your data is only on your phone, you control it entirely:

- **Uninstalling the app** erases everything it stored. Updating to a newer version does not.
- **Settings → Danger zone** lets you clear the lyrics cache, clear the album-art cache, or delete the current singer's song list and its history.
- **Import & Export** lets you export your data to a file first if you want to keep a copy. That file is handed to your phone's normal share sheet — the app never uploads it.

There is no "delete my account" to request and no data-access request to file, because there is no account and we hold no copy of anything.

## Where you got the app

If you installed KHost Cue from an app store, that store collects its own information about the download under its own privacy policy, which we neither control nor receive. This policy covers only what the app itself does.

## Changes to this policy

If the app ever gains a feature that changes what leaves your device, this page will be updated and its effective date changed before that feature ships. The page's full history is public in the wiki's revision log.

## Contact

Questions about this policy, or a privacy concern about the app, can be raised as an issue on the project's repository:

**https://github.com/riddlemd/KHost.Mobile/issues**

## See also

- [Privacy & network](Privacy-and-Network) — every outside service, permission and request, in detail
- [Settings reference](Settings-Reference) — every toggle named above
- [Import & export](Import-and-Export) — exporting your own data to a file
