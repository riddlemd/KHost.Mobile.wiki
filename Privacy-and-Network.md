# Privacy, permissions & network use

KHost Cue is local/offline-only today: there's no KHost Cue account, no login, and no server run by this app. It talks to a handful of third-party, keyless services only when a feature that needs them is used, and every one of those features can be switched off in [Settings](Settings-Reference). This page lists every outside service the app can contact, every permission it asks for, and exactly what leaves the device — verified against the app's code, not assumed.

## The headline

| Claim | Status |
|---|---|
| No account, no login | Confirmed. Switching who's singing (see [Singers](Singers)) is a local, PIN-less profile picker on the device — not an account of any kind. |
| No analytics, no crash reporting, no telemetry | Confirmed. The app includes no analytics, crash-reporting, or telemetry component of any kind — nothing on this device reports usage or errors anywhere. |
| No server run by this app | Confirmed. Every outside connection below goes to a third-party service (iTunes, Deezer, MusicBrainz, the Cover Art Archive, LRCLIB, Spotify, YouTube Music, GitHub) — none of them operated by KHost Cue. |
| Every outside request is keyless | Confirmed. Nothing below requires or sends an account, API key, or access token — see the table for exactly what each one does send. |

## Outside services the app can contact

| Service | When it's contacted | What's sent | How to switch it off |
|---|---|---|---|
| iTunes (Apple's public song-search service) | Adding or opening a song, or reviewing an import, while auto-fill is on | The song's title and artist as free text, plus your chosen catalogue region | **Enable Auto-fill Year & Genre**; the cover-art half of the same lookup is separately gated by **Show album art on song cards** |
| Deezer, cover-art fallback | iTunes had no cover for a song | The song's title and artist | **Show album art on song cards** |
| MusicBrainz and the Cover Art Archive, second cover-art fallback | Neither iTunes nor Deezer had a cover for a song, or Deezer couldn't be reached | The song's title and artist (to MusicBrainz); the matching album's ID (to the Cover Art Archive) | **Show album art on song cards** |
| Deezer, song search | You type a title (2+ letters) on the Add-a-song sheet; sent about 0.3 s after you stop typing | What you've typed in the title and artist fields | **Enable Song Search** |
| iTunes, song search fallback | Same moment as above, but only when Deezer can't be reached (or didn't answer within 3 seconds); after such a failure, iTunes is used directly for the next 10 minutes | What you've typed in the title and artist fields, plus your chosen catalogue region | **Enable Song Search** |
| Deezer, spelling fallback | iTunes found neither a match nor a "did you mean" for a song | The song's title and artist | **Enable Song Spelling Assistant** |
| Cover-image download | A song has a cover image found by any of the searches above | Nothing but the image request itself | **Show album art on song cards** |
| LRCLIB (lyrics lookup) | Tapping **View Lyrics** on a song not already saved in the on-device lyrics cache | The song's title and artist | **Enable "Lyrics" Button** |
| Spotify | Import & Export → pasting a Spotify playlist link | The playlist's ID, taken from the link you paste | Only reachable from Import & Export — leaving it alone is the same as switching it off |
| YouTube Music | Import & Export → pasting a YouTube Music playlist link | The playlist's ID, taken from the link you paste | Only reachable from Import & Export — leaving it alone is the same as switching it off |
| GitHub (release check) | Once per app launch, checking whether a newer version is out | Nothing song- or user-specific — a plain request for the list of published releases | **Enable Update Notifications** |
| YouTube / Spotify / KaraFun search (quick links) | Tapping the corresponding button on a song's detail sheet | Opens **externally**, in your browser or the matching app — the app itself doesn't fetch anything | Each has its own toggle — see [Lyrics & quick links](Lyrics-and-Quick-Links) |

A few things worth calling out:

- The iTunes/Deezer/MusicBrainz/LRCLIB lookups always carry the song's **title and artist as you typed them** (or as auto-filled) — never a device ID, account, or singer name.
- The Spotify/YouTube Music import sends **only the playlist ID** parsed from the link you paste — it never reads or sends anything from your own My Songs list.
- The GitHub release check sends **no identifying information at all**, not even your currently-installed version — the comparison happens on the device after the response comes back.
- The quick-link buttons (YouTube/Spotify/KaraFun) hand the search off to your phone's browser or the matching app to open — the app itself never fetches those pages.

## What never leaves the device

Everything below stays in the app's local storage on your phone and is never sent anywhere by any part of this app:

- **My Songs** — every song's title, artist, notes, genre, tags, year, Enjoyment rating, favorite flag, and status.
- **Performance history** — every logged sing: date, "how it went" rating, note, and which venue it's tagged to.
- **Tonight's set list** — the order, what's checked off, and which performance a check-off logged.
- **Singers** — names, colors, glyphs, and who's currently active.
- **Venues** — names, glyphs, KaraFun IDs, notes, and any saved location (only ever read locally, to work out which venue is nearest — see [Venues](Venues)).
- **Settings** — every toggle on the [Settings reference](Settings-Reference) page.
- **Lyrics and album-art caches** — local copies of what LRCLIB/iTunes/Deezer/the Cover Art Archive returned.
- **Your location** — read (only when auto-detect is on) to work out which saved venue is nearest; it's never sent anywhere by this app.

**QR codes are drawn on the device.** Showing a venue's songbook QR code (Venues → **Show QR Code**) contacts nothing — the code is generated on your phone from the venue's KaraFun link. No image is uploaded, and no QR-generating web service is involved. It works with the phone in airplane mode; only the person who *scans* it needs a connection, to open KaraFun.

A file you export (Import & Export) is handed to your phone's normal share sheet — the app itself never uploads it anywhere. See [Import & export](Import-and-Export).

## Permissions

| Permission | When it's asked for | What it's for | If you say no |
|---|---|---|---|
| Internet / network access | Granted automatically when the app is installed (Android); no separate prompt on iOS | Every request in the table above | Not something you can deny separately — without it, the online-only features above fail quietly |
| Camera | The first time you tap the QR-scan button next to a venue's KaraFun ID field | Scanning a venue's KaraFun QR code | The scan silently finds nothing; you can still paste the KaraFun link or type the ID by hand — every KaraFun field has a non-camera way in |
| Location, only while the app is open | Only when **Enable Venue Auto-detect** is on *and* at least one saved venue has a location saved on it — never otherwise | Automatically switching your active venue to the nearest one you've saved as you move | Auto-detect silently does nothing; you pick your venue manually from the header, same as always |
| Vibration | Granted automatically at install (Android) | The buzz on a QR-code scan, and on a press-and-hold gesture when **Enable Haptic Feedback** is on | No vibration; nothing else changes |

No microphone, contacts, photo-library, storage, or Bluetooth permission is ever requested.

## Your data at rest

Everything the app stores lives in the app's own private storage area on your phone, in plain (unencrypted) form — the app doesn't add its own encryption layer on top, so it relies on your phone's normal app-sandboxing (and, if you use one, your device passcode) to keep other apps out.

- On a normal phone, other apps can't read this storage. It becomes readable in plain text only through a full, unencrypted device backup or with developer (USB-debugging) access — not through ordinary use.
- **Updating the app to a newer version keeps everything.** Only **uninstalling** it erases your data.
- **Danger zone** in Settings: **Clear lyrics cache** and **Clear album art cache** delete those caches immediately, no confirmation asked — both re-fetch the next time they're needed, so nothing is lost for good. **Clear song list** deletes the current singer's whole My Songs list, including performance history, and does ask you to confirm first, since that one genuinely can't be undone. None of the three clears touch the network — they only delete files already on your phone.

## Making the app fully offline

Every online feature sits behind its own Settings toggle. With all of the following switched off, the app makes **no** outside requests at all, and everything else — My Songs, Tonight, Singers, Venues (picked manually), ratings and history, tags, and Surprise Me — keeps working normally:

| Setting (section) | Stops |
|---|---|
| Enable Auto-fill Year & Genre (My Songs) | The iTunes lookups |
| Show album art on song cards (My Songs) | The iTunes/Deezer/MusicBrainz cover-art lookups and downloads |
| Enable Song Spelling Assistant (My Songs) | The Deezer spelling-suggestion fallback |
| Enable Song Search (My Songs) | The Deezer search-as-you-type on the Add-a-song sheet, and its iTunes fallback |
| Enable "Lyrics" Button (Song Details) | The LRCLIB lookups (anything already cached still opens with no network) |
| Enable Venue Auto-detect (Venues) | Reading your location |
| Enable Update Notifications (App) | The GitHub release check |
| Enable "Find on YouTube/Spotify/KaraFun" Button (Song Details / KaraFun) | Hides each quick-link button; even left on, tapping one only opens your browser — the app itself never fetches anything |

Import & Export's Spotify/YouTube Music playlist import has no dedicated toggle — it's not reached unless you open Import & Export and paste a link yourself, so leaving it alone is the same as disabling it. See [Import & export](Import-and-Export).

## A note on diagnostic logging

A version of the app built for development can write local diagnostic logs (which requests it made, how they went) to the device for troubleshooting. This never happens in a normal release build of the app, and even when it does happen, those logs stay on the device — nothing is ever transmitted off it.

## See also

- [Settings reference](Settings-Reference) — every toggle named above, in full
- [Metadata & album art](Metadata-and-Album-Art) — the iTunes/Deezer/MusicBrainz lookups in detail
- [Lyrics & quick links](Lyrics-and-Quick-Links) — LRCLIB and the YouTube/Spotify/KaraFun buttons
- [Venues](Venues) — location auto-detect, the KaraFun QR scan flow, and sharing a venue's songbook as a QR code
- [Import & export](Import-and-Export) — the Spotify/YouTube Music playlist import, and exporting/importing your own data
