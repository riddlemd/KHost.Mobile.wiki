# KHost Cue

**You're on cue.** KHost Cue is a singer/patron companion app for [KHost](https://github.com/riddlemd/KHost) — a personal karaoke wishlist, an on-deck set list for tonight, and a performance history, all kept **on your device**.

It runs on **iOS and Android**, is built with **.NET 10 MAUI Blazor Hybrid**, and is **entirely local**: no account, no login, no server of its own.

## Start here

| If you want to… | Read |
|---|---|
| Install it and take the tour | [Getting started](Getting-Started) |
| Keep a list of songs you want to sing | [My Songs](My-Songs) |
| Line up a set for the night | [Tonight](Tonight) |
| Share the app with the whole table | [Singers](Singers) |
| Track the places you sing | [Venues](Venues) |
| Understand the stars and the history | [Ratings & history](Ratings-and-History) |
| Let the app pick for you | [Surprise me](Surprise-Me) |
| Look up lyrics and jump to YouTube/Spotify/KaraFun | [Lyrics & quick links](Lyrics-and-Quick-Links) |
| Move a list on or off the device | [Import & export](Import-and-Export) |
| Know why a lookup did what it did | [Metadata & album art](Metadata-and-Album-Art) |
| Change how anything behaves | [Settings reference](Settings-Reference) |
| Know what leaves the device | [Privacy, permissions & network use](Privacy-and-Network) |
| Read the privacy commitment itself | [Privacy policy](Privacy-Policy) |
| Fix something that's gone wrong | [FAQ & troubleshooting](FAQ-and-Troubleshooting) |

## Building on it

| Topic | Page |
|---|---|
| How the app is put together | [Architecture](Architecture) |
| Where data lives and how stores work | [Data storage](Data-Storage) |
| Razor components, JS interop, theming | [UI components](UI-Components) |
| iTunes, Deezer, MusicBrainz, LRCLIB, Spotify, YouTube Music, GitHub | [External services](Clients-Library) |
| Clone → build → deploy → test | [Building & testing](Building-and-Testing) |
| House style and the PR checklist | [Coding conventions & contributing](Conventions) |

## What it does

- **My Songs** — a wishlist of songs to sing, as searchable, filterable, swipeable cards with album-art covers.
- **Tonight** — an on-deck set for the venue on its own tab: reorder by drag, check each song off as you sing it.
- **Singers** — several people share one device, each with their own songs and set; the app re-tints to whoever's up.
- **Venues** — the places you sing, optionally auto-detected by location, each building its own history and go-to songs.
- **Ratings & history** — a "how it went" score per performance plus a separate enjoyment rating, with a confidence-weighted star that doesn't let one lucky night outrank a solid streak.
- **Lyrics** — looked up from LRCLIB and cached on device.
- **Auto-fill** — release year, genre and cover art from iTunes, with Deezer and MusicBrainz as cover-art fallbacks, plus a spelling check when a title is one slip off.
- **Import & export** — a whole singer profile, your venues, or songs pulled from a public Spotify or YouTube Music playlist.
- **Everything is optional** — every extra behaviour has a switch in [Settings](Settings-Reference), and every default reproduces how the app already behaved.

## License

[PolyForm Shield 1.0.0](https://github.com/riddlemd/KHost.Mobile/blob/main/LICENSE) — use, modify and self-host freely, including commercially; a competing hosted or rebranded offering needs a separate license. Bundled third-party components are listed in [THIRD-PARTY-NOTICES.md](https://github.com/riddlemd/KHost.Mobile/blob/main/THIRD-PARTY-NOTICES.md).
