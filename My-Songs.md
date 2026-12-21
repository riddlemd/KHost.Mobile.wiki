# My Songs

My Songs is your personal wishlist of songs you'd like to sing — nothing here comes from a shared server, it's what you've added on this device. It's the 📓 My Songs tab in the bottom bar, next to 🎤 Tonight.

## The list

Each song is a card. From top to bottom:

- Two small icon buttons in the top corners: **"Add to tonight"** (stacked-lines icon; it gains a check once the song is queued) and **"Add to favorites"** (★, fills in once tapped).
- **Title**, with a ⚠ next to it if the app thinks the spelling might be off — tap the card to see the suggestion.
- **Artist** (hidden if you didn't enter one).
- Genre, year, and up to 3 tags as small chips. A 4th tag or more collapses into a "+N" count.
- A ratings row: a red star average for **"how it went"** (blank as `—` until you've logged a performance) and a blue star rating for **Enjoyment**.

The card's background is the song's album art when the app has found one.

The heading above the list reads **"My songs (N)"** with your song count — it narrows to "X of Y" while a filter is active. The list loads more cards automatically as you scroll near the bottom.

## Adding a song

Tap the **＋** button (its accessible label is "Add a song you'd like to sing"). The form:

| Field | Notes |
|---|---|
| **Song title** | Required. |
| **Artist** | Optional. |
| **Genre** | A dropdown of preset genres. Marked ✨ — leave it blank and the app looks it up online after you add the song. |
| **Release year** | Free-text, up to 4 digits. Also marked ✨ for the same auto-lookup. If you type one, it must be a real year (1 through this year). |
| **Tags** | Only shown if tags are turned on in Settings — see Tags below. |

### Search as you type

With **Settings → My Songs → Enable Song Search** on (the default), typing two or more letters of a title opens a list of suggestions right under the field. You don't need the exact name: half a title, a missing apostrophe or a typo still finds it ("dont stop belie" finds Journey).

- **In My Songs** comes first: songs you already have that match. Tapping one **opens that song** instead of adding a duplicate. This part works offline.
- **Online** results come from Deezer, up to six, each with its cover. If Deezer isn't answering, iTunes fills in with the same kind of list, and the line under the results names whichever one answered. Versions of one song (remasters, live takes, re-recordings) are folded into one row with a **+N** badge, and covers and karaoke/tribute releases are left out. An online result you already have says **In My Songs ›** and opens yours.
- Typing in **Artist** narrows the same list.
- **Tapping an online result fills in the form**: title, artist and cover at once, then genre and year from the usual lookup a moment later (if auto-fill is on). Each filled field is marked **✨ from search**, and a card at the top shows what you picked. **Undo** on that card puts back what you'd typed. Everything stays editable, and changing the title or artist afterwards drops the pick (its cover won't follow you to a different song).
- A song added from a pick isn't looked up again in the background, because the lookup already happened.
- Offline, or if neither Deezer nor iTunes can be reached, the list says so and the form works exactly as before.

If the title and artist you typed already match a song you have, a warning appears ("You already have … in your list") and the button becomes **"Add anyway"** — tap it again to add a duplicate on purpose.

Tapping **"Add to my songs"** closes the form, jumps the sort to newest-added-first so your new song lands at the top, and — if you left genre or year blank — starts a background lookup that fills them in once it returns (favorites turned on still sit above the group).

## Editing and deleting

**Edit** — open a song's card, then tap **Edit**. It has the same fields as Add, plus a **Notes** box (free text — Notes only exists on Edit, not on Add). Changing the title or artist clears any cached cover art and starts a fresh lookup for the new title/artist.

**Delete** — swipe a card to the left past about 40% of its width and let go.
- If **Settings → My Songs → "Confirm before deleting a song"** is on, you're asked first: *"Remove this song? … drops off your song list, along with its history."*
- If it's off, the song is removed immediately and a bar appears at the bottom: *"Removed "Title""* with an **Undo** button, for a few seconds (the exact length is a setting — see [Settings reference](Settings-Reference)). Undo brings back the exact same entry, history and all.

## Search, filters, sort

**Search** — the box at the top, placeholder **"Search songs or artists"**, matches your text against either field as you type.

**Filters** — tap the funnel icon (**"More filters"**; it shows a dot when something's active) to open the filter sheet:

| Filter | How it works |
|---|---|
| **Genre** | Pick any number — only genres actually used by a song in your list are listed. Songs matching *any* checked genre show. |
| **How it went** | Pick from **Not rated** or ★ through ★★★★★. Matches the rounded "how it went" average. |
| **Enjoyment** | Same star choices, matched against your Enjoyment rating. |
| **Tags** | Only shown when tags are on and at least one song has one. Has its own **Any / All** switch — match songs with *any* checked tag, or *every* checked tag. |
| **Release year** | Two dropdowns — the earliest year and the latest — above a two-handle slider that sets the same range. Each lists only the years your own songs were released in, and only the ones that end can actually take: the latest starts at whatever the earliest is set to, and the earliest stops at the latest. Widen either end and the other's list grows back. Only shown when your list spans two or more different years. |

Active filters (not the search text) show as removable pills above the list; **"Clear all"** in the sheet clears every filter but leaves your search text alone.

**Sort** — one dropdown labeled **Sort**, with these choices: **Song, Artist, How it went, Enjoyment, Last performance, Added**, plus one **▲/▼** button next to it that flips the direction. Song and Artist start ascending (A→Z); How it went, Enjoyment, Last performance, and Added start descending (highest/most recent first). A song you've never performed sorts to the bottom under "Last performance"; an unrated song sorts to the bottom under "How it went."

## Favorites

Tap ★ on a card to favorite a song. Two Settings toggles affect favorites:
- **"Float favorites to the top"** (on by default) — keeps every favorited song above non-favorites no matter what sort is active; your chosen sort still orders each group.
- **"Scroll to song when favorited"** — starring a song scrolls the list to its new position.

## Tags

If **Settings → My Songs → "Show song tags"** is on, you can label songs with your own free-text tags (up to 12 per song, 30 characters each) — type one and press **Enter** or **,** to add it, or tap a suggestion chip to reuse a tag you've already used elsewhere. They show as small chips on the card and can be filtered on in the funnel sheet.

## Gestures

- **Tap** a card to open its details.
- **Swipe left** past about 40% of the card's width to delete it (see Deleting, above).
- **Press and hold** does nothing extra on this list — it's used elsewhere in the app (setting the active venue or singer) but not here.

Tapping one of the card's own buttons (the tonight/favorite icons) or anything inside an open sheet doesn't trigger the tap or swipe gesture.

## 🎲 Surprise me

A round button on this screen picks a random song for you — see [Surprise me](Surprise-Me) for how the pick works and what its press-and-hold options do.

## See also

- [Tonight](Tonight) — the on-deck set list the "Add to tonight" button feeds
- [Ratings & history](Ratings-and-History) — how "how it went" is calculated and how to log a performance
- [Metadata & album art](Metadata-and-Album-Art) — how genre/year auto-fill and cover art lookups work
- [Lyrics & quick links](Lyrics-and-Quick-Links) — YouTube, Spotify, KaraFun, and in-app lyrics from a song's detail sheet
- [Settings reference](Settings-Reference) — every toggle mentioned above
