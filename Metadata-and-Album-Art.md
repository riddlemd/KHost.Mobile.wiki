# Metadata & Album Art

When you're missing a song's genre, year, or cover, KHost Cue can look it up for you online, and it can flag a title or artist name that looks like a typo. This page covers what gets filled in, when, and where the data comes from.

## Auto-fill (year, genre, cover)

With Settings → My Songs → **Enable Auto-fill Year & Genre** on (*"Attempt to lookup year and genre when you add, open, or import songs."*), the app looks a song up online whenever you:

- **Add** a song with a blank Genre or Year,
- **Open** a song's details that hasn't been looked up yet, or
- **Import** a playlist and review it before adding.

The lookup needs both a title and an artist — if you left the artist blank, there's nothing to compare a result against, so it's skipped. Only fields you left blank are ever filled in; a genre or year you typed yourself is never overwritten. **Music catalogue region** (Settings → App) picks which country's catalogue is searched, which also affects which language a genre name comes back in — a local-language artist can be missing entirely from another region's catalogue. Changing the region only affects lookups from that point on; it doesn't reach back and redo songs already looked up.

### A song is only ever looked up once

Once a lookup for a song finishes — whether it found something or not — that song won't be auto-looked-up again. This keeps the app from repeatedly asking the same free online service about a song it already has an answer for.

**The practical effect:** if you've had a song in your list for a while, a later lookup pass won't revisit it, even if a new metadata-driven feature is added down the line, or you turn auto-fill on after having had it off. The one thing that does re-open the lookup is **editing that song's title or artist** — since that's effectively a different song to look up, editing it clears whatever the old lookup found and lets the app try again on the new spelling.

## Cover art

Cover art comes from the same online search that fills in genre and year — when a match is found, its cover image is used. When it has no cover for the song (this is common for less mainstream releases), the app tries two more art sources in turn (Deezer, then MusicBrainz with its Cover Art Archive). **Those extra sources supply art only** — it doesn't have reliable release-year data, so year and genre always come from the first source, never the fallback, even when the fallback did supply the cover.

- Gated on Settings → My Songs → **Show album art on song cards** (*"Use each song's cover as its card background. Covers are cached on this device."*) — turning it off stops all cover lookups and downloads and clears art from every card.
- Covers are fetched only for songs actually visible on screen as you scroll — not your whole list at once — so opening the app doesn't kick off hundreds of downloads.
- Downloaded covers are cached on the device, so a cover found once doesn't need to be re-fetched every time you open the app.
- **Danger zone → Clear album art cache** (Settings) deletes every cached cover — the button shows a live count of how many are cached. Cleared covers re-download the next time you view those songs; nothing about your song list is lost.

## The ⚠ spelling check

When a lookup finds no exact match for a song, but one online result reads as a near-miss — a likely typo rather than a different song — the song gets a ⚠ next to its name, both on its [My Songs](My-Songs) card and at the top of its detail sheet. In the detail sheet, tapping ⚠ unfolds a suggestion: *"Did you mean **[title]** — **[artist]**?"* with two answers:

- **Use this** — corrects the title/artist to the suggested spelling and looks the corrected song up fresh, filling in genre/year/cover from the now-exact match.
- **Not a typo** — dismisses the suggestion for good. Because the song has already been looked up once, no later automatic check will raise the same suggestion again.

Gated on Settings → My Songs → **Enable Song Spelling Assistant** (*"Flag a name that's one slip from the provider's spelling."*) — it's a plain on/off toggle. Turning it off only stops the ⚠ hint; auto-fill still looks up genre, year and cover art as usual.

**When it won't catch a typo:** the check needs at least one of title or artist to be spelled *exactly* right, so it has something solid to anchor the correction to. If both are off — for example a badly truncated title alongside a misspelled artist — nothing gets flagged, because there's no reliable way to tell that from a genuinely different song. A near-miss also has to be a small slip (a couple of characters at most, and not on a very short word) — a title that's shortened, like "Dear Maria" for "Dear Maria, Count Me In," is too different from the full title to be offered as a correction, even though it's the same song.

## Privacy

Every lookup on this page is a plain, anonymous request — no account, sign-in, or API key is used for any of it, and only the song's title/artist (and, for the main lookup, your chosen catalogue region) is sent. Each piece can be turned off independently:

| To stop | Turn off |
|---|---|
| Genre/year lookups and the primary cover source | Enable Auto-fill Year & Genre |
| All cover lookups and downloads (every source) | Show album art on song cards |
| The ⚠ "did you mean" hint | Enable Song Spelling Assistant |

See [Privacy & network](Privacy-and-Network) for the full list of every outside service the app can contact, and [Settings reference](Settings-Reference) for every toggle in one place.

## See also

- [My Songs](My-Songs) — the card and detail sheet these lookups feed
- [Settings reference](Settings-Reference) — every toggle mentioned above
- [Import & export](Import-and-Export) — the same auto-fill lookup runs during an import's review step, paced by the **Import lookup speed** setting
- [Privacy & network](Privacy-and-Network) — exactly what's sent to which outside service, and how to go fully offline
