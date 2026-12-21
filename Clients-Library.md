# External services (`KHost.Mobile.Clients`)

`KHost.Mobile.Clients` is the standalone library for every outward-facing lookup the app makes: playlist import, metadata auto-fill, song search, cover-art/spelling fallback, lyrics, and the update check. It has no MAUI dependency, and every feature follows the same four-piece shape (see below).

## The library's contract

- **`net10.0`, no MAUI.** References `Microsoft.Extensions.Http`, so the library can register its own typed `HttpClient`s; otherwise pure BCL (`System.Net.Http`, `System.Text.Json`, `System.Text.RegularExpressions`).
- **Every service implementation is `internal sealed`** — `ITunesTrackMetadataLookup`, `ITunesSongSearch`, `DeezerCoverArtLookup`, `DeezerSpellingSuggestionLookup`, `DeezerSongSearch`, `MusicBrainzCoverArtLookup`, the `Fallback/` chains, `LrcLibLyricsClient`, `GitHubReleaseClient`, `SpotifyImportService`, `YouTubeMusicImportService`. Only the Abstractions interfaces, result types and exceptions are public, so a caller names the capability and never learns which vendor answered. Most parsers/matchers follow suit as `internal static` (`ITunesResponseParser`, `ITunesSongSearchParser`, `DeezerCoverArtParser`, `DeezerSuggestionParser`, `DeezerSongSearchParser`, `DeezerArtistMatcher`, `MusicBrainzCoverArtParser`, `LrcLibResponseParser`, `GitHubReleaseParser`, `VersionTag`, every `Matching/` type) — the Spotify/YouTube Music playlist-URL and embed parsers (`SpotifyPlaylistUrl`, `SpotifyEmbedParser`, `YouTubeMusicPlaylistUrl`, `YouTubeMusicPlaylistParser`) stay `public`. `KHost.Mobile.Clients.csproj` grants `<InternalsVisibleTo>` to both `KHost.Mobile.UnitTests` and `KHost.Mobile.IntegrationTests`, which is how the internal parsers stay reachable by test.
- A platform MAUI head can reference a plain `net10.0` library, but not the reverse. Keeping the boundary one-directional is why `HttpClient` is *injected* into every client type rather than `new`'d — via `AddKHostClients` (`src/KHost.Mobile.Clients/Project.cs`), the library's own registration extension. A head calls it once, passing the `User-Agent` string (the library can't read the app's own version) and an optional `configureHandler` callback the head uses to chain its own logging handler onto every client — the library itself does no logging.
- See [Architecture](Architecture) for how this library sits in the overall layering, and [Conventions](Conventions) for the house style these patterns are drawn from (`AGENTS.md` → "Pattern: client backend").

## The per-feature pattern

**Contracts and backends live in different projects.** The vendor-neutral interfaces, result types and exceptions are in `src/KHost.Mobile.Abstractions/Clients/` (`Metadata/`, `CoverArt/`, `Search/`, `Lyrics/`, `Updates/`); this library holds only the implementations, one folder per vendor (`Apple/`, `Deezer/`, `LrcLib/`, `GitHub/`, `MusicBrainz/`, `Spotify/`, `YouTubeMusic/`) plus `Fallback/` (chains that put two vendors behind one interface) and the internal `Matching/` helpers they share. `JsonElementExtensions` lives in `src/KHost.Mobile.Common/Json/`. A new backend is a new folder here — never a change to Abstractions. Every feature follows the same four-piece shape:

| Piece | Role |
|---|---|
| `IFoo` interface | The public contract; `<summary>` documents what "no result" vs. an exception means. |
| `Foo` implementation | `HttpClient` injected via primary constructor (never `new`'d). Does HTTP + status-code error mapping only — no parsing logic. |
| `FooParser` (static) | "Pure — no network." Turns a response string into the DTO. Manual `JsonDocument` traversal — no reflection serializer (that's the host's convention, `System.Text.Json` source-gen, not the client's). |
| `FooException` | One `sealed class FooException(string message, Exception? inner = null) : Exception(message, inner)` per feature, message written to be shown directly in the UI. |

Registered as a typed client inside `AddKHostClients` (`src/KHost.Mobile.Clients/Project.cs`): `Add(services.AddHttpClient<IFoo, Foo>(...))`, where the local `Add` helper runs whatever `configureHandler` the host passed in. The host calls `AddKHostClients` once, from `src/KHost.Mobile/MauiProgram.cs`: `builder.Services.AddKHostClients(userAgent, http => http.AddHttpMessageHandler<LoggingHttpMessageHandler>())`.

## Service table

| Feature | Interface | Implementation | Upstream endpoint | Auth | Returns | Exception |
|---|---|---|---|---|---|---|
| Metadata auto-fill | `ITrackMetadataLookup` | `Apple/ITunesTrackMetadataLookup.cs` | `itunes.apple.com/search` | Keyless, rate-limited (~20 req/min) | `TrackLookupResult` (a `TrackMetadata` match, a `TrackSuggestion`, or neither) | `MetadataLookupException` |
| Cover-art fallback | `ICoverArtLookup` | `Fallback/FallbackCoverArtLookup.cs` → `Deezer/DeezerCoverArtLookup.cs`, then `MusicBrainz/MusicBrainzCoverArtLookup.cs` | `api.deezer.com/search`; `musicbrainz.org/ws/2/recording` + `coverartarchive.org/release-group/{id}` | Keyless; Deezer ~50 req/5s per IP, MusicBrainz 1 req/s + descriptive User-Agent | `string?` (an absolute cover URL, or null) | `CoverArtLookupException` |
| Spelling-suggestion fallback | `ISpellingSuggestionLookup` | `Deezer/DeezerSpellingSuggestionLookup.cs` | `api.deezer.com/search` | Keyless, ~50 req/5s per IP | `TrackSuggestion?` | *(never throws — see below)* |
| Song search (Add-a-song type-ahead) | `ISongSearch` | `Fallback/FallbackSongSearch.cs` → `Deezer/DeezerSongSearch.cs`, then `Apple/ITunesSongSearch.cs` | `api.deezer.com/search` (plain free text, `limit=25`); `itunes.apple.com/search` (`entity=song`, `limit=25`) | Keyless; Deezer ~50 req/5s per IP, iTunes ~20 req/min | `IReadOnlyList<SongSearchHit>?`: null = couldn't search, empty = no matches | *(never throws — caller cancellation only)* |
| Lyrics | `ILyricsLookup` | `LrcLib/LrcLibLyricsClient.cs` | `lrclib.net/api/search` | Keyless | `LyricsResult?` | `LyricsLookupException` |
| Spotify playlist import | `ISpotifyImportService` | `Spotify/SpotifyImportService.cs` | `open.spotify.com/embed/playlist/{id}` | Keyless (public embed page) | `SpotifyPlaylistImport` | `SpotifyImportException` |
| YouTube Music playlist import | `IYouTubeMusicImportService` | `YouTubeMusic/YouTubeMusicImportService.cs` | `music.youtube.com/playlist?list={id}` | Keyless (public page) | `YouTubeMusicPlaylistImport` | `YouTubeMusicImportException` |
| Update check | `IUpdateLookup` | `GitHub/GitHubReleaseClient.cs` | `api.github.com/repos/riddlemd/KHost.Mobile/releases` | Keyless (anonymous GitHub REST API) | `ReleaseInfo?` | *(never throws — degrades to `null`)* |

## iTunes (`Apple/`)

`ITunesTrackMetadataLookup.LookupAsync(title, artist)` builds:

```
https://itunes.apple.com/search?term={artist} {title}&entity=song&limit=25&country={region}
```

- `term` is built from `TrackTextNormalizer.Normalize`-d text, not the raw string — iTunes' typo tolerance breaks on punctuation (`"All Time Low Dear Maria, Count Me Inn"` returns nothing; the same query without the comma finds it). The parser re-verifies every candidate against the raw title/artist regardless, so this is safe.
- `limit=25`, **not the top hit**: iTunes ranks by popularity, so a cover can outrank the real recording.
- `country` comes from `ILookupOptions.CatalogueRegion` (default `US`) — it decides which catalogue answers at all; a local-language artist can simply be absent from another region's catalogue.
- `ITunesResponseParser.ParseBestMatch` walks `results[]` and only trusts a row where **both** `trackName` and `artistName` normalize-equal the request — a right-title/wrong-artist cover (or vice versa) is rejected. First such row wins; `releaseDate` (`"2004-06-08T07:00:00Z"`) is sliced to its leading 4 digits for `Year`, and `artworkUrl100` is rewritten to `artworkUrl300` (the dimensions are just path text) to serve a sharper image without inflating the base64-encoded cache.
- No exact match → falls through to `TrackSuggestionFinder.Best` for a near-miss suggestion (see Matching below).
- HTTP 403 or 429 → `MetadataLookupException("Lookups are rate-limited right now — wait a moment and try again.")`.

## Deezer cover art (`Deezer/DeezerCoverArtLookup.cs`)

Fallback consulted **only when iTunes returns no cover** — its field-scoped query surfaces album deep cuts iTunes' popularity ranking misses. The ordering is not decided here: `SongEnricher` (Infrastructure) owns which source is asked and when, so these backends stay independent of each other.

```
https://api.deezer.com/search?q=artist:"{artist}" track:"{title}"&limit=10
```

- The quotes keep a multi-word title/artist together in Deezer's field-scoped syntax.
- **Art only.** Deezer's `release_date` is the *digital-availability* date, not the original release, so year/genre always stay with iTunes; `SongListItem.ArtworkLookedUp` gates re-lookup.
- `DeezerCoverArtParser` requires both `title` and `artist.name` to match. Artist matching goes through `DeezerArtistMatcher` (see below), not plain equality — it accepts real-world variants like `"White Stripes"` vs `"The White Stripes"`.
- Deezer signals quota/other faults as a **200 response with an `"error"` object**, not an HTTP status — the parser checks for that key first and treats it as "no cover", same as a genuine miss.
- Picks the first available field from `cover_big` → `cover_xl` → `cover_medium` → `cover_small` → `cover` (500×500 is "sharp enough without bloating the cached image").
- HTTP 429 → `CoverArtLookupException("Deezer cover-art lookups are rate-limited right now.")`.

### `DeezerArtistMatcher` (internal, shared by cover-art and spelling parsing)

Tokenizes both artist strings (lowercased, accent-stripped via `TrackTextNormalizer.Normalize`, then splits on spaces and drops the stop-words `the`/`and`/`a`), and accepts:
- an exact token-set match, or
- a **subset** match either direction, **as long as the shorter side has ≥2 meaningful tokens** — that admits `"Hall & Oates"` ⊆ `"Daryl Hall & John Oates"` while rejecting a single-token coincidence (`"Prince"` ⊄ `"Prince Royce"`) or a same-first-name mismatch (`"Bo Burnham"` vs `"Bo Hazard"`).

## Deezer song search (`Deezer/DeezerSongSearch.cs`)

```
https://api.deezer.com/search?q={artist} {title}&limit=25
```

- Plain free text for the same reason as the spelling fallback: the field-scoped form is exact-only and finds nothing for a half-typed or misspelled title.
- Asks for 25 because folding versions together shrinks the list. The UI shows 6.
- `DeezerSongSearchParser` reads the reply into `SongCandidate`s, and `Matching/SongHitFolder` (shared with the iTunes fallback) tidies them: it drops covers and karaoke/tribute/compilation acts (title asides like "Cover of", artists like "80's Greatest Hits"), folds versions of one song together on `TrackTextNormalizer.Normalize(title) + artist` and counts them in `OtherVersions`, shows the plainest version (a title with no aside), strips version asides and " - Remastered …" suffixes for display, and moves "(feat. X)" onto the artist line.
- Each hit carries two covers: `ArtworkUrl` (`cover_big`, kept on the song once it's added) and `ThumbnailUrl` (`cover_medium`, for the 40 px row).
- The UI debounces 300 ms and cancels the previous search on each keystroke, so a typed title costs a handful of calls.

## Fallback chains (`Fallback/`)

Deezer told developers on 19 Dec 2026 that it is closing developers.deezer.com and ending **unauthenticated** API access in January 2027 (no exact date, no migration path). Every Deezer call here is unauthenticated, so the two features users would notice losing each sit behind a chain, registered in `Project.cs`. The vendors are typed clients registered as themselves, and the chain is what `ISongSearch` / `ICoverArtLookup` resolve to. `ProjectTests` fails if a vendor is registered straight onto either interface again.

**`FallbackSongSearch`**: Deezer, then iTunes.
- iTunes is asked only when Deezer returns **null** (offline, refused, error body) or takes longer than **3 s** (a shutdown might hang rather than refuse). An **empty** Deezer result is a real answer and is returned as-is, because asking iTunes too would double calls against its ~20-a-minute limit.
- The caller's own cancellation (a newer keystroke) still propagates and never reaches iTunes.

**`FallbackCoverArtLookup`**: Deezer, then MusicBrainz.
- MusicBrainz is asked when Deezer found **no cover** as well as when it **failed**. It's a one-shot background lookup, so it's worth filling Deezer's gaps too.
- Deezer failed and MusicBrainz answered (cover or "none"): that answer stands. Both failed: the fallback's `CoverArtLookupException` is rethrown, so the song stays unflagged and is retried another time.

**`PrimaryOutage`** (singleton, shared by both chains): after a Deezer failure *that the fallback survived*, Deezer is skipped for 10 minutes, then probed again. When both fail the phone is offline, so Deezer is not rested. A Deezer "no cover" reply neither rests nor clears it, because a shut-down Deezer may answer with an error body that parses as "no cover". Elapsed time comes from `TimeProvider.GetTimestamp()`.

## iTunes song search (`Apple/ITunesSongSearch.cs`)

```
https://itunes.apple.com/search?term={artist} {title}&entity=song&limit=25&country={region}
```

- Only reached through `FallbackSongSearch`. The term is normalised like the metadata lookup's (punctuation trips iTunes' fuzzy matching), and the region comes from `ILookupOptions`.
- `ITunesSongSearchParser` maps rows to `SongCandidate`s and hands them to `Matching/SongHitFolder`, the same tidy-up the Deezer results get (covers dropped, versions folded, plainest title shown). A fallback answer therefore looks exactly like a Deezer one. Covers: `artworkUrl100` resized to 300 px (kept, same as the metadata lookup) and 200 px (row thumbnail).
- Same 2-character minimum as Deezer. 403/429 (iTunes' rate-limit answers), any other HTTP failure, offline or a timeout → `null`.
- Every `SongSearchHit` carries `Source` ("Deezer" / "iTunes"), which the panel's footer credits.

## MusicBrainz cover art (`MusicBrainz/`)

The second cover-art fallback, behind Deezer.

```
https://musicbrainz.org/ws/2/recording?query=recording:"{title}" AND artist:"{artist}" AND status:official&fmt=json&limit=25
https://coverartarchive.org/release-group/{id}
```

- Quotes and backslashes inside the phrases are escaped, so a title can't break out of its phrase.
- **Choosing the album is the hard part.** One song sits on dozens of releases (Now That's What I Call Music, live bootlegs, soundtracks), and MusicBrainz's relevance score ranks them level with the studio album. So `MusicBrainzCoverArtParser.ReleaseGroups` uses relevance only to gate recordings (normalised title **and** joined artist credit must match). It then picks releases by kind: `Official` status, the artist's own credit (no "Various Artists"), no secondary type (Compilation, Live, Soundtrack…), Album before EP before Single, earliest date first. It offers up to 3 release groups. Measured live, that lands *Let's Face It* for the Bosstones' "The Impression That I Get" and *Hot Fuss* for "Mr. Brightside".
- The Cover Art Archive listing for each candidate is read until one has a front image. `FrontCover` takes the 500 px thumbnail (else `large`, else the original) and upgrades `http://` to `https://`. A 404 there means "no art uploaded" and moves on to the next candidate.
- **Limits:** MusicBrainz requires a descriptive User-Agent (set at registration from the host's `userAgent`) and **1 request a second**. `MusicBrainzThrottle` (singleton) spaces every search 1.1 s apart app-wide. A 503 (its rate-limit and load-shedding answer) is retried once after a two-interval back-off, then thrown as `CoverArtLookupException`. The archive isn't rate-limited and skips the throttle.

## Deezer spelling suggestion (`Deezer/DeezerSpellingSuggestionLookup.cs`)

Fallback consulted **only when iTunes offered neither a match nor its own suggestion**, and only when the cover-art search also came up empty — a cover found by exact title+artist proves the spelling is already right. `SongEnricher` (Infrastructure) applies that gate; this backend just answers when asked.

```
https://api.deezer.com/search?q={artist} {title}&limit=10
```

- **Plain free-text**, not the field-scoped `artist:"…" track:"…"` form the cover-art lookup uses: the field-scoped query is exact-only (a typo returns zero results), while plain free-text is typo-tolerant (`"Radiohead Creap"` → `"Creep — Radiohead"`). This is a separate HTTP call, not a second reading of the cover-art response.
- **Never throws.** `SuggestAsync` catches `HttpRequestException`/`TaskCanceledException` and returns `null` (after `ThrowIfCancellationRequested()` for a genuine caller cancel) — this is a hint, so a rate limit, a network blip, or an unusable payload all degrade silently rather than surfacing to the caller. (`IUpdateLookup` is the library's other "never throws" contract — see below.)
- Parsing reuses `DeezerArtistMatcher.Matches` as the suggestion path's artist-variant tolerance, so a band-name variant anchors a match instead of being reported as a misspelling.

## LRCLIB lyrics (`LrcLib/LrcLibLyricsClient.cs`)

Base address (`https://lrclib.net/`) and the fair-use-required `User-Agent` are set once, inside `AddKHostClients` (`src/KHost.Mobile.Clients/Project.cs`), using the `userAgent` string the host passes in — the header is built here, but the version string behind it comes from the host, which is the only side that can read the app's own version:

```
api/search?q={artist} {title}
```

- `LrcLibResponseParser.ParseFirst` takes the **first record that actually carries lyrics** (`plainLyrics` non-blank) or is flagged `instrumental` — not just the first hit outright — so a metadata-only row doesn't win over a later one with a real lyrics body. If nothing in the response carries lyrics, it falls back to the first result anyway (matched title/artist shown, no body).
- `SyncedLyrics` (time-synced LRC) is parsed onto `LyricsResult` but unused today — kept for a possible future synced view.
- HTTP 404 → `null`, "no match", not an error (the response is disposed either way to release the pooled connection). HTTP 429 → `LyricsLookupException("Lyrics lookups are rate-limited right now — wait a moment and try again.")`.
- See [Lyrics & quick links](Lyrics-and-Quick-Links) for the on-device caching layer (`ILyricsCache`) that sits in front of this client in the host.

## Spotify playlist import (`Spotify/`)

Backend: the **public embed page**, not an authenticated API — `open.spotify.com/embed/playlist/{id}`, which renders its tracklist server-side and serves a stripped page to non-browser clients. Every request sets a normal desktop-Chrome `User-Agent` per-request (`SpotifyImportService.BrowserUserAgent`), so the injected `HttpClient` itself needs no special configuration.

- `SpotifyPlaylistUrl.TryParseId` accepts a web URL (`open.spotify.com/playlist/{22-char-id}?si=…`), a `spotify:playlist:{id}` URI, or a bare 22-char base62 id.
- `SpotifyEmbedParser` extracts the `<script id="__NEXT_DATA__" type="application/json">…</script>` blob and searches it **by property name** (`trackList`) rather than a fixed nesting path, since the embed player's Next.js prop shape is unofficial and can shift between Spotify deploys. A titleless row is skipped defensively.
- Each track's `subtitle` field is the artist string; the Spotify track id is parsed off `uri` (`spotify:track:{id}`), kept for a possible future de-dupe/library-linking step.
- **Capped at ~100 tracks** — the embed has no pagination without a token. `LikelyTruncated` is set (not "was truncated", since the real total is unknowable) when the raw list hit that ceiling.
- HTTP 404 → `SpotifyImportException("That playlist couldn't be found — make sure it's public.")`.
- A data blob that is present but unparseable (a truncated or reshaped response) is wrapped as `SpotifyImportException` too, not left to escape as a raw `JsonException` — the import UI catches the domain exception and nothing else.

## YouTube Music playlist import (`YouTubeMusic/`)

Backend: the **public playlist page** (`music.youtube.com/playlist?list={id}`), page-scraped — no API key. Every request sets a browser `User-Agent` plus `Accept-Language: en-US,en;q=0.9` (for stable English titles).

- `YouTubeMusicPlaylistUrl.TryParseId` accepts a `?list=…` query on `music.youtube.com`/`youtube.com`, a `browse/VL{id}` link (the `VL` browse-endpoint prefix is stripped), or a bare id (13+ chars, to avoid confusing an 11-char *video* id for a playlist id).
- The page embeds its data as `initialData.push({ …, data: '<JS-escaped JSON>' })` — a **single-quoted JS string** with `\xNN`/`\uNNNN` escapes, so `YouTubeMusicPlaylistParser` hand-scans for the first *unescaped* quote to find the string body, then JS-unescapes it before it's valid JSON at all (`JsUnescape`). A page can carry several such blobs; the parser tries each and keeps whichever parses to the most track rows.
- Tracks are read from `musicResponsiveListItemRenderer.flexColumns[]` — column 0 is the title, column 1 the artist — found by walking the tree for that property name so a layout shuffle doesn't break it. Rows without a resolvable `VideoId` (checked first on `playlistItemData.videoId`, falling back to a tree search for a `watchEndpoint.videoId`) are dropped.
- `LikelyTruncated` is true when the parsed JSON contains a `continuationItemRenderer` node — the presence of a continuation token, not a track count, is what signals more pages exist (YouTube's internal continuation API isn't called).
- Playlist name comes from `<title>…</title>`, HTML-decoded, with a trailing `" - YouTube Music"`/`" - YouTube"` suffix stripped.
- A private/invalid playlist still returns **HTTP 200** with an error state baked into the page — that's caught by the parser's "no tracks found" check, not treated as a transport error; a genuine non-200 status is what maps to `YouTubeMusicImportException`.

## GitHub Releases update check (`GitHub/GitHubReleaseClient.cs`)

Base address (`https://api.github.com/`), `User-Agent`, and `Accept: application/vnd.github+json` are set the same way, inside `AddKHostClients` (GitHub's REST API rejects a request with no `User-Agent`).

```
repos/riddlemd/KHost.Mobile/releases?per_page=20
```

- Newest ~20 releases (already newest-first) is enough to find the highest version.
- `GitHubReleaseParser.ParseNewest` skips `draft` releases but **keeps pre-releases** (every current build is a preview). It re-derives the max by parsing each `tag_name` into a `System.Version` rather than trusting the feed's declared order. The parsing is `VersionTag.TryParse` (`GitHub/VersionTag.cs`), which strips a leading `v`/`V` and any `-prerelease`/`+build` suffix — `v0.4.0-beta.1` → `0.4.0`. It is internal to this folder: a release tag is a GitHub convention, and nothing else in the app produces one.
- `ReleaseInfo.Version` is the already-parsed `System.Version`, not the raw tag, so a caller compares rather than re-parses.
- **The app's own version is parsed by a different rule.** `IAppVersionParser`/`AppVersionParser` (`src/KHost.Mobile.Infrastructure/Services/AppVersionParser.cs`, injected — `MauiAppUpdateService` takes it via its primary constructor) reads `ApplicationDisplayVersion` and ignores a `-prerelease`/`+build` suffix — a suffixed `versionName` is ordinary on an Android dev build, and refusing one would silently disable the update check on exactly those builds — but it does **not** strip a leading `v`, because that is a git-tag convention and iOS requires `CFBundleShortVersionString` to be period-separated digits. The two-line overlap with `VersionTag` stays duplicated rather than shared: `VersionTag` is internal to Clients, which sits below Infrastructure, so sharing it would invert the layering.
- **Never throws** — a network/HTTP failure or empty/unparseable feed all return `null` ("nothing new"), matching the update check's best-effort nature; the user-facing switch is Settings → *"Enable Update Notifications"*.

## `Matching/` — shared suggestion algorithm

Three internal, pure (no-network) types shared by every "did you mean…?" path (iTunes's own suggestion and both Deezer fallbacks):

**`TrackTextNormalizer.Normalize(value)`** — lowercases, strips parenthetical/bracketed asides (`"(feat. X)"`, `"(Remastered 2011)"`, `"[Live]"`), cuts at a trailing qualifier (`" feat."`, `" feat "`, `" featuring "`, `" ft. "`, `" ft "`, `" - "`), strips accents (Unicode `NormalizationForm.FormD` + drop `NonSpacingMark`), folds every remaining non-alphanumeric char to a space, and collapses whitespace. `StripAsides(value)` is the display-safe sibling — drops the same bracketed asides but leaves case/punctuation intact, for text that will be shown or written back rather than compared.

**`TrackSimilarity.TypoEdits(candidate, wanted)`** — both inputs already normalized. Returns the Levenshtein edit distance when it's small enough to read as a typo, else `null`:
- `MaxEdits = 2` — more than 2 edits is a different word, not a slip.
- `MinLengthPerEdit = 5` — an edit must cost at least 5 characters of the longer string per edit (so 1 edit needs a 5+ char word, 2 edits need 10+), which is why `"Yes"`/`"Yet"` and `"Africa"`/`"America"` are correctly kept as different songs rather than "corrected" into each other.
- Zero edits (an identical string) returns `null` too — that's a match, not a correction.
- The Levenshtein fill bails out early once every cell in a row exceeds `max`, keeping a scan over a results page cheap.

**`TrackSuggestionFinder.Best(candidates, wantTitle, wantArtist, artistMatches)`** — for each candidate (raw title/artist off the source, unnormalized), it requires **one field to match exactly and the other to be within `TypoEdits` of it**: `(titleExact, artistMatches) = (true, false)` anchors on title and treats the artist string as the typo candidate, and vice versa. Both exact is a match, so the candidate is skipped and `Best` can return `null` for a result set that contained the song all along; both wrong is treated as "a different song," not two simultaneous typos — that's the guard against a same-titled cover by a different artist being offered as a "correction." The `artistMatches` predicate is injected so a source with its own notion of an acceptable artist variant (Deezer's `DeezerArtistMatcher`) never has that variant mistaken for a misspelling; iTunes has no such notion, so it passes plain normalized equality. The winner is the candidate with the **fewest edits** across the whole result set, returned via `StripAsides` on both fields so a version suffix (`"Creep (Acoustic)"`) isn't written into the correction.

All three types are covered directly by `tests/KHost.Mobile.UnitTests/Clients/Matching/TrackTextNormalizerTests.cs`, `TrackSimilarityTests.cs` and `TrackSuggestionFinderTests.cs` — reachable despite being `internal` thanks to `<InternalsVisibleTo Include="KHost.Mobile.UnitTests" />` in `KHost.Mobile.Clients.csproj`. Both constants are pinned at their exact boundary, so changing `MaxEdits` or `MinLengthPerEdit` fails the suite rather than silently shifting what gets flagged.

This under-reports: most of a real wishlist legitimately isn't in either catalogue, and a looser rule would flag dozens of correctly-spelled songs and train users to ignore the ⚠ hint. See [Lyrics & quick links](Lyrics-and-Quick-Links) and the app's Settings → spelling-suggestion level for how the host surfaces (or hides) what this algorithm finds — that level is read entirely in `KHost.Mobile`; the thresholds above are fixed constants in the library, not configurable per call.

## `JsonElementExtensions` (`src/KHost.Mobile.Common/Json/`)

Three null-safe navigation helpers over `JsonElement`, shared by every parser above instead of hand-checking `TryGetProperty`/`ValueKind` at each call site:

| Method | Behavior on a missing/wrong-kind property |
|---|---|
| `Str(name)` | `null` |
| `Bool(name)` | `false` |
| `Prop(name)` | a default (`Undefined`) `JsonElement` |

`Prop` is what makes a chained read like `item.Prop("artist").Str("name")` degrade gracefully instead of throwing when an upstream response shape shifts.

## Error handling contract

Every network client in this library follows one rule: **"no result" returns `null`/`None` and never throws; only a genuine network or HTTP failure throws the feature's domain exception.** In code, that's the same filter idiom everywhere:

```csharp
HttpResponseMessage response;
try
{
    response = await httpClient.GetAsync(url, cancellationToken).ConfigureAwait(false);
}
catch (Exception ex) when (ex is HttpRequestException or TaskCanceledException)
{
    // Check first: a caller cancel must stay an OperationCanceledException, not become a domain error.
    cancellationToken.ThrowIfCancellationRequested();
    throw new FooException("A message written to be shown directly in the UI.", ex);
}
```

- `ThrowIfCancellationRequested()` runs **before** wrapping, so a genuine caller cancellation always surfaces as `OperationCanceledException`, never masquerades as a domain failure.
- The response is disposed on every exit path (`using var _ = response;`) so the pooled connection is released even on a throw.
- `ConfigureAwait(false)` is used on every await in this library (it's non-UI, background code) — the one documented exception to that rule is the UI-thread JSON *stores* in `KHost.Mobile`, which is a different project.
- Two clients weaken this contract further, both documented above: `DeezerSpellingSuggestionLookup` never throws at all (a hint degrading to "no suggestion"), and `GitHubReleaseClient` never throws either (an update check degrading to "nothing new").

## Logging: none in this library

`KHost.Mobile.Clients` currently has no logging — no `ILogger<T>`, no log calls. Logging happens in Infrastructure and the app head:

- `src/KHost.Mobile.Infrastructure/Diagnostics/LoggingHttpMessageHandler.cs` is a `DelegatingHandler` chained onto every typed client via the `configureHandler` callback `src/KHost.Mobile/MauiProgram.cs` passes to `AddKHostClients` (`http => http.AddHttpMessageHandler<LoggingHttpMessageHandler>()`). It logs method/URL at `Information` on the way out, status/elapsed time at `Information` on the way back, and (only when `Debug` is enabled, and only for a textual content type — never an image download) a truncated response body at `Debug` (capped at 4000 chars via `MaxBodyChars`, buffered up to `MaxBufferBytes` = 1 MiB before it's skipped).
- This is the one logging seam because it captures what the **native platform HTTP stack** actually sent/received on-device (Android `HttpClientHandler` → OkHttp), which a desktop reproduction of the library's own logging could miss.
- Providers/filters are `#if DEBUG`-gated in `MauiProgram.cs` — Debug build routes to logcat via `AndroidLogcatLoggerProvider`; Release stays quiet.

## Adding a new client

1. Create the feature folder under `src/KHost.Mobile.Clients/` (folder name = namespace).
2. Write `IFoo` (interface, documents the "no result" vs. exception contract) and `FooException` (`sealed class FooException(string message, Exception? inner = null) : Exception(message, inner)`).
3. Write `Foo` — `internal sealed`, primary constructor takes `HttpClient httpClient` (and any `I*Options` bridge type the library needs but can't read from `IAppSettings` directly, mirroring `ILookupOptions`). HTTP + status-code mapping only; delegate parsing to a static parser.
4. Write `FooParser` — `internal static`, "pure — no network," manual `JsonDocument` traversal via the `Json/JsonElementExtensions.cs` helpers (`Str`/`Bool`/`Prop`), tolerant of an unexpected shape (skip, don't throw).
5. Register it inside `AddKHostClients` (`src/KHost.Mobile.Clients/Project.cs`): `Add(services.AddHttpClient<IFoo, Foo>(http => { /* base address, headers */ }))` — base address/headers go here, inside the library; the host's `configureHandler` (chaining `LoggingHttpMessageHandler`) reaches every client through the `Add` helper without this file naming it.
6. Add unit tests under `tests/KHost.Mobile.UnitTests/` for the parser (pure, no network — the bulk of coverage) and a lightweight test for the service's error-mapping (rate-limit/HTTP-error → the right exception). `Foo`/`FooParser` being `internal` still reaches the test project via `KHost.Mobile.Clients.csproj`'s `<InternalsVisibleTo>`. See [Building & testing](Building-and-Testing).

```csharp
// src/KHost.Mobile.Clients/Foo/IFoo.cs
namespace KHost.Mobile.Clients.Foo;

public interface IFoo
{
    Task<FooResult?> LookupAsync(string query, CancellationToken cancellationToken = default);
}

// src/KHost.Mobile.Clients/Foo/FooException.cs
public sealed class FooException(string message, Exception? innerException = null)
    : Exception(message, innerException);

// src/KHost.Mobile.Clients/Foo/Foo.cs
internal sealed class Foo(HttpClient httpClient) : IFoo
{
    public async Task<FooResult?> LookupAsync(string query, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrWhiteSpace(query))
            return null;

        HttpResponseMessage response;
        try
        {
            response = await httpClient.GetAsync($"search?q={Uri.EscapeDataString(query)}", cancellationToken)
                .ConfigureAwait(false);
        }
        catch (Exception ex) when (ex is HttpRequestException or TaskCanceledException)
        {
            cancellationToken.ThrowIfCancellationRequested();
            throw new FooException("Couldn't reach the lookup service. Check your connection and try again.", ex);
        }

        using var _ = response;
        if (!response.IsSuccessStatusCode)
            return null;   // or throw, depending on whether a non-200 here is meaningful

        var json = await response.Content.ReadAsStringAsync(cancellationToken).ConfigureAwait(false);
        return FooParser.Parse(json);
    }
}

// src/KHost.Mobile.Clients/Foo/FooParser.cs
internal static class FooParser
{
    public static FooResult? Parse(string json)
    {
        if (string.IsNullOrWhiteSpace(json)) return null;
        JsonDocument doc;
        try { doc = JsonDocument.Parse(json); }
        catch (JsonException) { return null; }
        using (doc)
        {
            // manual traversal via JsonElementExtensions.Str/Bool/Prop
            return null;
        }
    }
}
```

## See also

- [Architecture](Architecture) — where this library sits in the app's overall layering and DI graph.
- [Metadata & album art](Metadata-and-Album-Art) — how `ITrackMetadataLookup`/`ICoverArtLookup` results are consumed and cached in the host.
- [Lyrics & quick links](Lyrics-and-Quick-Links) — the `ILyricsLookup` consumer and its on-device cache.
- [Import & export](Import-and-Export) — the `ISpotifyImportService`/`IYouTubeMusicImportService` consumer flow.
- [Conventions](Conventions) — the house style this page's patterns are drawn from.
- [Building & testing](Building-and-Testing) — how to run `KHost.Mobile.UnitTests` against the parsers here.
