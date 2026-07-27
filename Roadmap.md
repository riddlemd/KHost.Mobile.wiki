# Roadmap & cross-repo topology

KHost Cue is the singer/patron-facing companion to [KHost](../KHost), the open-source karaoke host. This page covers where the three related repos sit, what the app does today, and the deferred server-integration slice that connects it to the cloud relay.

## Where the three repos sit

Three repos, kept as siblings under `repos/`:

```
repos/
├── KHost/            PUBLIC — the desktop karaoke host (Blazor Server + Avalonia). Untouched by mobile.
├── KHost.Online/     PRIVATE — the cloud relay (ASP.NET Core: REST + SignalR) + KHost.Contracts (the wire DTOs).
└── KHost.Mobile/     THIS repo — the MAUI Blazor Hybrid app.
```

| Repo | Visibility | Role |
|---|---|---|
| `KHost` | Public | Desktop karaoke host software (Blazor Server + Avalonia). Not touched by mobile work. |
| `KHost.Online` | Private | Cloud relay (ASP.NET Core: REST + SignalR); also owns `KHost.Contracts`, the wire DTOs shared with every client. |
| `KHost.Mobile` | This repo | The MAUI Blazor Hybrid app (iOS + Android) covered by this wiki. |

## Today's state — local/offline only

**Everything below this line is planned, not shipped.** As of now:

- The app is **local/offline only** — a personal, on-device karaoke wishlist and "tonight" set list. It does **not** talk to any server.
- `KHost.Mobile` **builds standalone**. Confirmed directly in the project files: neither `KHost.Mobile/KHost.Mobile.csproj` nor `KHost.Mobile.Clients/KHost.Mobile.Clients.csproj` has a `ProjectReference` (or package reference) to `KHost.Online` or `KHost.Contracts` — `KHost.Mobile.csproj` only references the sibling `KHost.Mobile.Clients` project, and `KHost.Mobile.Clients.csproj` has no project or package references at all.
- The `KHost.Contracts` reference has been **removed for now** so this repo doesn't depend on a private sibling to build. It returns when the online slice lands.
- See [Architecture](Architecture) and [Data storage](Data-Storage) for how the current local-only design works.

## The deferred online slice

Eventual slice: **join venue → search library → request song → live queue**, against `KHost.Online`.

When it lands, `KHost.Mobile.Clients` gains a typed HTTP client plus a `HubConnection`-based server client, and re-takes a `KHost.Contracts` reference (removed for now so this repo builds standalone). `KHost.Online`'s REST slice is already scaffolded and runtime-verified in its own repo.

### Planned REST + SignalR surface

All route strings live in `KHost.Contracts/Routes.cs` (in `KHost.Online`):

| Method | Route (`Routes.Api.*`) | Purpose |
|---|---|---|
| POST | `/api/venues/join` | join code + display name → session token (`Bearer`) |
| GET | `/api/songs/search?q=` | filtered library (auth required) |
| POST | `/api/queue/request` | add self to queue for a song; broadcasts `QueueUpdated` |
| GET | `/api/queue` | current queue snapshot |
| Hub | `/hubs/queue` | SignalR push — connect with `?access_token=<sessionToken>` |

### Auth

Planned auth for the first slice is an **opaque server-side session token**, sent as `Authorization: Bearer <token>` — a deliberate stand-in for a signed JWT later. The demo venue join code is `DEMO`.

### Push methods (`IQueueClient`)

The SignalR hub interface pushes three events to a connected client:

- `QueueUpdated(queue)`
- `NowPlayingChanged(nowPlaying?)`
- `YoureUpNext()`

## How the contract will be consumed

`KHost.Contracts` (DTOs + the `IQueueClient` hub interface) lives in the `KHost.Online` repo — it *is* the server's public API surface. Mobile consumes it as either:

- a published **NuGet package** (the same way the public `KHost` client will consume it), or
- a relative project reference during build-out.

**Hard rule:** `KHost.Contracts` must stay a plain `net10.0` library with **zero package references**. Reason: a platform MAUI head (like `KHost.Mobile`) can consume a base `net10.0` library, but a base library cannot consume something that pulls in MAUI or platform-specific packages. Keeping the contract dependency-free is what keeps that direction open.

## The boundary rule

**Never** reference `KHost.Abstractions`/`Domain`/EF from mobile. The wire contract (`KHost.Contracts`) is a projection of the host's domain model, not the domain model itself — mobile only ever sees the DTOs meant for the wire, never the server's internal types.

## What the current architecture already does to make this drop-in

The local-only design was built so a server-sync implementation can slot in later without UI rework:

- **Interface-first local stores** — every local store (`ISongListStore`, `ITonightStore`, `ISingerStore`, …) is consumed by the UI only through its interface, never the concrete `JsonFile*` implementation. A server-backed implementation can replace the JSON file behind the same interface.
- **The `KHost.Mobile.Clients` seam** — outward-facing lookups (Spotify/YouTube Music import, iTunes/Deezer enrichment, LRCLIB lyrics, GitHub Releases updates) already live in a MAUI-free client library with typed `HttpClient`s. The future `KHost.Online` client (typed HTTP + `HubConnection`) is a natural addition to this same project.
- **`LoggingHttpMessageHandler`** is already chained onto every typed client in `MauiProgram`, so a new server client gets the same on-device request/response logging seam for free.
- **`SongListItem.LibrarySongId`** is a reserved field, already present, earmarked for the future online-library link.

See [Architecture](Architecture) and [External services](Clients-Library) for the current implementation details, and [Data storage](Data-Storage) for how the local JSON stores work today.

## Other known gaps

- **PWA / shared UI**: Razor UI currently lives directly in `KHost.Mobile/Components/`. If a PWA build is ever wanted, components would be extracted into a Razor Class Library (`KHost.Mobile.UI`) — the Hybrid design deliberately keeps that door open, but no such extraction is planned or scheduled.
