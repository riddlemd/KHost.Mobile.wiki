# Singers

KHost Cue supports several people sharing one phone — pass it around the table and each person keeps their own list. There's no login and no PIN: switching who's active is just a tap (or a press-and-hold).

## What's per-singer vs. shared

| Per-singer | Shared by everyone on the device |
|---|---|
| [My Songs](My-Songs) wishlist | [Venues](Venues) list |
| [Tonight](Tonight) set | App settings (every toggle and tunable) |
| My Songs filters, sort, and scroll position | |

Switching singers swaps which wishlist and Tonight set you're looking at, and restores that person's own filters and scroll position right where they left it. Venues and settings stay the same for everyone.

## Switching who's active

Two ways to switch, plus an accessible fallback:

- **Header avatar** — tap the avatar in the header (labeled *"Singing as [name]. Switch singer"*) to open **"Who's singing?"**. It lists every singer with a ✓ on the active one, and a **"Manage singers ›"** link to the full Singers page.
- **Press and hold** on the Singers page — hold a row to switch to that singer, confirmed with a short buzz if **Settings → Enable Haptic Feedback** is on.
- **Accessible equivalent** — tapping a row instead opens that singer's editor, which has a **"Switch to this singer"** button doing the same thing (only shown when you're not already looking at the active singer).

## Re-tinting

The moment you switch, the app's accent color changes to that singer's chosen color — buttons, active states, highlights, all of it — instantly, no restart needed.

## The Singers page

Open it from the header **⋮** menu → **Singers**. Each row shows the singer's avatar (their icon, or the first letter of their name in their color) and name, with an **Active** label on whoever's active. The page shows the hint **"Press and hold a singer to switch to them."** Tap **＋ Add** to add someone new.

## Adding, editing, and deleting a singer

Tap **＋ Add**, or tap a row, to open the singer editor:

| Field | Notes |
|---|---|
| Name | Required — up to 16 characters. Save is disabled until you enter one. |
| Color | Pick an accent color from the icon picker — this is what re-tints the app when they're active. |
| Icon | Optional emoji for the avatar. Leave it unset and the avatar shows the first letter of their name instead. |

**Deleting a singer** — offered in the editor, but only when there's more than one singer; the last one can't be removed. Deleting the active singer automatically hands "active" to another singer first, so the app is never left with no one selected.

**This is destructive**: deleting a singer permanently deletes their My Songs wishlist and their Tonight set from the device, along with their saved list view (filters/sort/scroll). There's no undo and no way to keep just their songs — back up first with [Import & export](Import-and-Export) if you want to keep a record.

## First run

The very first time you open the app (or the first time after updating from an older single-user version), it creates a default singer named **"Me"**. If you already had a song list or Tonight set from before multiple singers existed, that list is carried over automatically as "Me"'s data — nothing is lost.

## Moving a singer to another device

There's no cloud sync between devices. To move a singer's list to a new phone, export it and import it there by hand — see [Import & export](Import-and-Export).

## See also

- [My Songs](My-Songs)
- [Tonight](Tonight)
- [Venues](Venues)
- [Ratings & history](Ratings-and-History)
- [Settings reference](Settings-Reference)
- [Import & export](Import-and-Export)
