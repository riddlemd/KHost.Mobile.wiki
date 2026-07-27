# Architecture

How KHost Cue is put together: the MAUI Blazor Hybrid shell, the two-project boundary, the service inventory, and app lifecycle/session state. This page is developer-facing — for build/test commands see [Building & testing](Building-and-Testing), for coding conventions see [Conventions](Conventions).

## What a MAUI Blazor Hybrid app is here

KHost Cue is a native app (a real Android `Activity` / iOS `UIApplicationDelegate` / Windows/Catalyst app) that hosts its entire UI in a `BlazorWebView` — a WebView control pointed at the app's own bundled `wwwroot`, running the Razor components in `Components/` **in-process**. There is no HTTP round-trip between the UI and the C# it calls: Blazor Hybrid runs the same .NET runtime as the native app, in the same process, and a component's `@code` block calls a service directly. This is why `MainPage.xaml` is a single-page native shell (`KHost.Mobile/MainPage.xaml`, `MainPage.xaml.cs`) wrapping one `BlazorWebView` — routing between "pages" is Blazor's own `Router` (`Components/Routes.razor`), not native navigation.

This shape was chosen so the UI (`Components/`), local stores (`Services/`), and models (`Models/`) can be one shared Razor/C# codebase across iOS and Android, while still getting a first-class native shell for platform integration — back-button handling, safe-area insets, haptics, the QR scanner, native HTTP stack — that a pure web app couldn't reach. Three kinds of code run:

- **C# in-process** — everything under `Components/`, `Services/`, `Models/`: runs on the same runtime as the native shell, no serialization boundary.
- **JS interop** — `wwwroot/js/*.js`, one module per feature (`swipe.js`, `album-art.js`, `insets.js`, `theme.js`, `sheet.js`, …), for things only the DOM/WebView can do: gesture recognition, `IntersectionObserver`-driven visibility, `blob:` object URLs, CSS variable pushes. Bound once via `window.kh<Feature>.register(...)`; C#↔JS round-trips use `DotNetObjectReference` + `[JSInvokable]` (see [Conventions](Conventions) → Blazor component pattern).
- **No HTTP to a first-party server** — the app is local/offline only today (see the Roadmap note in [Roadmap](Roadmap)). The only outbound HTTP is to third-party keyless APIs (iTunes, Deezer, LRCLIB, GitHub Releases, the Spotify/YouTube Music public embed/playlist endpoints) via `KHost.Mobile.Clients`.

## The two projects

| Project | Role | Constraints |
|---|---|---|
| `KHost.Mobile` | The MAUI head — Razor UI (`Components/`), local JSON stores (`Services/`), platform services (location, haptics, QR scan, safe-area insets), logging. | Depends on MAUI; is the only project allowed to reference platform APIs or `Microsoft.Extensions.Logging`. |
| `KHost.Mobile.Clients` | Standalone client library — the outward-facing lookups: playlist import (`Spotify/`, `YouTubeMusic/`), iTunes metadata (`Enrichment/`), Deezer cover-art/spelling fallback (`Deezer/`), LRCLIB lyrics (`Lyrics/`), GitHub-Releases update check (`Updates/`). | **Zero package references, MAUI-free, pure BCL.** No `ILogger`, no MAUI types. |

The rule the boundary enforces: **`KHost.Mobile.Clients` must stay a plain `net10.0` library a platform head can consume, never the reverse.** A base `net10.0` library can be referenced from a MAUI head; a MAUI project can never be referenced back down into a plain-BCL one. This is also why logging lives only in `KHost.Mobile` (see Layering rules below) and why `HttpClient` is injected into the Clients types rather than `new`'d there — base address, headers, and the logging handler are all configured at the DI registration site in `MauiProgram.cs`, not inside the library.

This same `net10.0`-with-zero-references shape is why the (currently removed) `KHost.Contracts` package from `KHost.Online` will be consumable from here when the online slice lands — see [Roadmap](Roadmap).

## Target frameworks

```xml
<TargetFrameworks>net10.0-android</TargetFrameworks>
<TargetFrameworks Condition="!$([MSBuild]::IsOSPlatform('linux'))">$(TargetFrameworks);net10.0-ios</TargetFrameworks>
<TargetFrameworks Condition="$([MSBuild]::IsOSPlatform('windows'))">$(TargetFrameworks);net10.0-windows10.0.19041.0</TargetFrameworks>
<TargetFrameworks Condition="$([MSBuild]::IsOSPlatform('osx'))">$(TargetFrameworks);net10.0-maccatalyst</TargetFrameworks>
```

(`KHost.Mobile/KHost.Mobile.csproj`)

| Head | Built where | Purpose |
|---|---|---|
| `net10.0-android` | Any OS | The shipping Android target; **the green signal on Windows** (iOS can't build there). |
| `net10.0-ios` | macOS only (needs a paired Mac) | The shipping iOS target. |
| `net10.0-windows10.0.19041.0` | Windows only | Fast Blazor-UI iteration with no emulator (`dotnet run`). |
| `net10.0-maccatalyst` | macOS only | The Mac equivalent of the Windows head — dev-only layout preview, no shipping product; pinned to the 393×852 mobile-preview viewport by `App.PinToMobilePreviewViewport` (`KHost.Mobile/App.xaml.cs`). |

**Restore evaluates every declared TFM even when you build a single head with `-f`.** A build of just `net10.0-android` still fails at restore until the iOS/Windows/Catalyst workloads (whichever the OS condition adds) are installed — `dotnet workload restore KHost.Mobile/KHost.Mobile.csproj` installs exactly the declared set. `MauiVersion` is pinned to `10.0.80` in the csproj on purpose (a known Android 16 launch crash in the workload-default 10.0.20) — see [Building & testing](Building-and-Testing) for the full gotcha.

## Service inventory

Every row below is registered in `KHost.Mobile/MauiProgram.cs`. All local stores follow the interface-first pattern in [Conventions](Conventions) (see Layering rules, next section).

| Interface | Implementation | Lifetime | Job |
|---|---|---|---|
| `IAppDataDirectory` | `MauiAppDataDirectory` | Singleton | Resolves the private data folder path; abstracted so stores stay unit-testable off-device. |
| `ISongListStore` | `JsonFileSongListStore` | Singleton | The wishlist (`SongListItem`s), namespaced per singer (`song-list-{id}.json`). |
| `ITonightStore` | `JsonFileTonightStore` | Singleton | The on-deck set list (`TonightEntry`s), namespaced per singer (`tonight-{id}.json`). |
| `IVenueStore` | `JsonFileVenueStore` | Singleton | Saved venues (shared across singers). |
| `ISingerStore` | `JsonFileSingerStore` | Singleton | The device's singer roster; seeds the default singer and migrates legacy single-user files. |
| `ILocationProvider` | `MauiLocationProvider` | Singleton | Best-effort device location via MAUI Geolocation. |
| `IVenueLocator` | `MauiVenueLocator` | Singleton | Turns a location fix into the nearest saved venue and sets it active. |
| `IAppSettings` | `MauiAppSettings` | Singleton | Every user-facing toggle/tunable, persisted via MAUI Preferences. |
| `IAppSession` | `AppSession` | Singleton | Ephemeral per-launch state — active singer/venue, smart-landing/tutorial resolution, per-singer My Songs view state. Never persisted. |
| `ILyricsCache` | `JsonFileLyricsCache` | Singleton | On-device cache of LRCLIB lyrics lookups. |
| `IAlbumArtCache` | `AlbumArtCache` | Singleton | Downloads/caches cover-art bytes to disk; pulls a pooled `HttpClient` per download. |
| `IAlbumArtService` | `AlbumArtService` | **Scoped** | Per-song cover view + fetch orchestration for the WebView. See exception below. |
| `ILinkLauncher` | `MauiLinkLauncher` | Singleton | Opens a URL outside the WebView (YouTube/Spotify quick links). |
| `IHaptics` | `MauiHaptics` | Singleton | Short confirm-vibration for press-and-hold gestures. |
| `ISafeAreaInsets` | `SafeAreaInsets` | Singleton | Holds the measured system-bar/cutout insets (Android only needs this; iOS's WebView surfaces `env()` natively). |
| `IBackButtonService` | `BackButtonService` | Singleton | Registry the Android back button consults to close the top-most open overlay instead of navigating. |
| `IQrScanner` | `MauiQrScanner` (Android/iOS) / `UnsupportedQrScanner` (other heads) | Singleton | Native QR scan for the KaraFun venue link; a no-op stub keeps DI resolvable everywhere. |
| `IYouTubeMusicImportService` | `YouTubeMusicImportService` (Clients) | Typed HTTP client | Public YouTube Music playlist import. |
| `ISpotifyImportService` | `SpotifyImportService` (Clients) | Typed HTTP client | Public Spotify playlist import. |
| `ILookupOptions` | `AppLookupOptions` | Singleton | Bridges the settings-backed catalogue region into Clients, which can't read `IAppSettings` itself. |
| `ITrackMetadataLookup` | `ITunesTrackMetadataLookup` (Clients) | Typed HTTP client | Year/genre/cover-art-URL auto-fill (iTunes Search API). |
| `ICoverArtLookup` | `DeezerCoverArtLookup` (Clients) | Typed HTTP client | Cover-art fallback when iTunes returns none. |
| `ISpellingSuggestionLookup` | `DeezerSpellingSuggestionLookup` (Clients) | Typed HTTP client | Spelling-suggestion fallback when iTunes offers neither a match nor a correction. |
| (named client `"album-art"`) | — | Named HTTP client | Cover-image byte downloads for `IAlbumArtCache` (20 s timeout). |
| `ILyricsClient` | `LrcLibLyricsClient` (Clients) | Typed HTTP client | LRCLIB lyrics lookup. |
| `IUpdateClient` | `GitHubReleaseClient` (Clients) | Typed HTTP client | Reads this repo's GitHub Releases feed. |
| `IAppUpdateService` | `MauiAppUpdateService` | Singleton | Once-per-launch "is there a newer version?" check + session dismissal. |

**`IAlbumArtService` is deliberately `AddScoped`, not `AddSingleton`.** It talks to the WebView through `IJSRuntime`, and `IJSRuntime` is itself scoped in Blazor Hybrid — Blazor Hybrid creates one DI scope per `BlazorWebView`. A singleton registration would capture whichever `IJSRuntime` happened to resolve first (or none), and every subsequent JS transfer would silently fail (the object-URL calls in `wwwroot/js/album-art.js` never reach the live WebView). Because the app has exactly one `BlazorWebView`, scoped is still effectively app-wide — the one instance is shared by My Songs and Tonight — it just has to be scoped to line up with `IJSRuntime`'s own lifetime. `IAlbumArtCache` (the disk-cache layer underneath it, no JS interop) stays a plain singleton.

## Layering rules

- **Interface-first local stores.** Every local store (`ISongListStore`, `ITonightStore`, `IVenueStore`, `ISingerStore`, `ILyricsCache`) is bound to a JSON-file implementation today, with UI code depending only on the interface. This is deliberate groundwork for the [Roadmap](Roadmap): when the online slice lands, a server-backed implementation can be swapped in behind the same interface with **no UI change**.
- **Logging only in the MAUI head.** `ILogger<T>` is injected via primary constructor throughout `KHost.Mobile`; `KHost.Mobile.Clients` never references `Microsoft.Extensions.Logging` — it stays pure BCL so it can be published as a headless NuGet package later. Providers are `#if DEBUG`-gated in `MauiProgram.cs` (Debug → Android logcat via `AndroidLogcatLoggerProvider`, `KHost.Mobile/Platforms/Android/AndroidLogcatLoggerProvider.cs`; Release stays quiet).
- **`LoggingHttpMessageHandler` chains onto every typed HTTP client** (`KHost.Mobile/Diagnostics/`), registered once as `AddTransient<LoggingHttpMessageHandler>()` and attached via `.AddHttpMessageHandler<LoggingHttpMessageHandler>()` on each `AddHttpClient<...>()` call in `MauiProgram.cs`. It's the one seam that captures what the **native** platform HTTP stack actually sent and received on-device (WinHTTP / NSURLSession / Android's HTTP stack differ from what .NET's abstractions show you) — useful for diagnosing a lookup that "should" have matched but didn't.

## App lifecycle & session state

- **Bootstrap sequencing.** `Components/Layout/MainLayout.razor` gates the whole shell behind `_ready`: `OnInitializedAsync` calls `ISingerStore.EnsureSeededAsync()` (seeds a default singer / migrates legacy files on first run), resolves the active singer from `IAppSettings.LastActiveSingerId` (falling back to the first singer), and calls `IAppSession.SetActiveSinger(...)` — only then does it render the header/content/nav. This ordering exists because the per-singer song-list/tonight stores read the active singer id to pick their file, so it must be set before any personal page loads.
- **`IAppSession`** (`KHost.Mobile/Services/IAppSession.cs`, impl `AppSession`) holds everything ephemeral and per-launch, never persisted: `LandingResolved`/`TutorialResolved` (one-time-per-launch guards), `MySongsViewFor(singerId)` (per-singer filter/sort/scroll state, since the page component itself is disposed on navigation), `ActiveVenueId`/`ActiveVenuePinned`, and `ActiveSingerId` — each with a `Changed` event the UI subscribes to.
- **Smart landing.** The first time My Songs loads in a session, it checks `IAppSession.LandingResolved`; if unset, it routes to Tonight when a set is already queued, else stays on My Songs, then sets `LandingResolved = true` so later navigation is never bounced. Configurable via `IAppSettings.LaunchDestination` (`"smart"` / `"songs"` / `"tonight"`).
- **`IBackButtonService` / `BackButtonOverlayGuard`.** Components that own a dismissible overlay (a sheet, the header ⋮ menu) register a close-callback via `BackButtonOverlayGuard` while mounted; `MainActivity.OverlayBackPressedCallback` (`KHost.Mobile/Platforms/Android/MainActivity.cs`) consults `IBackButtonService.HandleBack()` on every hardware/gesture back press, closing the newest-registered overlay instead of minimizing the app. Two back presses with nothing left open triggers a "press back again to exit" toast within a 2 s window. The service is a no-op on iOS (no hardware back button) but still resolves via DI so shared components stay platform-agnostic.
- **`ISafeAreaInsets`.** Android's WebView never populates CSS `env(safe-area-inset-*)`, so `MainActivity.InsetPublisher` measures the system-bars ∪ display-cutout union on every window-insets pass and calls `ISafeAreaInsets.Set(top, bottom)`; `MainLayout.OnAfterRenderAsync` pushes those values into the `--kh-inset-*` CSS variables via `khInsets.set` (`wwwroot/js/insets.js`). iOS never pushes (values stay 0), so the CSS `max()` falls through to the native `env()` there instead.

## Diagram

```mermaid
flowchart TB
    subgraph Native["Native shell (per-platform head)"]
        MainActivity["MainActivity.cs (Android)<br/>AppDelegate.cs (iOS/Catalyst)"]
        BackCB["OverlayBackPressedCallback"]
        Insets["InsetPublisher"]
    end

    subgraph WebView["BlazorWebView (in-process, wwwroot origin)"]
        Components["Components/*.razor<br/>(Pages, Layout, sheets)"]
        JS["wwwroot/js/*.js<br/>swipe, album-art, insets, sheet, theme"]
    end

    subgraph Services["KHost.Mobile/Services (DI, MauiProgram.cs)"]
        Stores["ISongListStore / ITonightStore /<br/>IVenueStore / ISingerStore / ILyricsCache"]
        Session["IAppSession / IAppSettings"]
        Platform["IHaptics / IQrScanner /<br/>ISafeAreaInsets / IBackButtonService"]
        AlbumArt["IAlbumArtService (scoped) →<br/>IAlbumArtCache (singleton)"]
    end

    subgraph Clients["KHost.Mobile.Clients (pure BCL)"]
        Lookups["ITrackMetadataLookup (iTunes)<br/>ICoverArtLookup / ISpellingSuggestionLookup (Deezer)<br/>ILyricsClient (LRCLIB) / IUpdateClient (GitHub)"]
    end

    subgraph Disk["Device storage"]
        JSON["FileSystem.AppDataDirectory/Data/*.json<br/>song-list-{id}.json, tonight-{id}.json, venues.json,<br/>singers.json, lyrics-cache.json, settings"]
        ArtCache["Data/album-art/*"]
    end

    Net(("Third-party APIs<br/>(keyless, best-effort)"))

    Components <--> JS
    Components --> Stores
    Components --> Session
    Components --> Platform
    Components --> AlbumArt
    JS -.->|"DotNetObjectReference / [JSInvokable]"| Components
    MainActivity --> BackCB --> Platform
    MainActivity --> Insets --> Platform
    Stores --> JSON
    AlbumArt --> ArtCache
    AlbumArt --> Lookups
    Stores -.->|"auto-fill / suggestion"| Lookups
    Lookups -->|"LoggingHttpMessageHandler"| Net
```

## Platform-specific bits

Everything under `KHost.Mobile/Platforms/<head>/` is the minimum native glue a Blazor Hybrid app needs; app logic never lives here.

| Path | Head | Purpose |
|---|---|---|
| `Platforms/Android/MainActivity.cs` | Android | The single `Activity` (`MauiAppCompatActivity`). Wires `InsetPublisher` (edge-to-edge safe-area insets → `ISafeAreaInsets`), sets white status-bar icons, and installs `OverlayBackPressedCallback` (back button → `IBackButtonService`, plus the "press back again to exit" toast). |
| `Platforms/Android/MainApplication.cs` | Android | `MauiApplication` subclass; `CreateMauiApp()` just calls `MauiProgram.CreateMauiApp()`. |
| `Platforms/Android/AndroidLogcatLoggerProvider.cs` | Android | Debug-only `ILoggerProvider` writing to logcat under the `KHostCue` tag — `AddDebug()` alone is silent on a debugger-less `-t:Run` deploy. |
| `Platforms/Android/AndroidManifest.xml` | Android | Permissions (location, camera for QR scan), app metadata. |
| `Platforms/iOS/AppDelegate.cs`, `Program.cs` | iOS | `MauiUIApplicationDelegate` subclass; same `CreateMauiApp()` bridge as Android. |
| `Platforms/iOS/Info.plist`, `Resources/PrivacyInfo.xcprivacy` | iOS | App metadata and Apple's required privacy-manifest declarations. |
| `Platforms/MacCatalyst/AppDelegate.cs`, `Program.cs`, `Info.plist`, `Entitlements.plist` | Mac Catalyst | Same delegate bridge; Catalyst-specific entitlements/plist for the dev-preview head. |
| `Platforms/Windows/App.xaml(.cs)`, `Package.appxmanifest`, `app.manifest` | Windows | WinUI app shell + packaging manifest for the dev-iteration head. |
| `KHost.Mobile/MainPage.xaml(.cs)` | All | The one `ContentPage` hosting the `BlazorWebView`; also disables Android's native WebView overscroll stretch (`OverScrollMode.Never`) since CSS `overscroll-behavior` doesn't reach it. |
| `KHost.Mobile/App.xaml.cs` | All | `CreateWindow` sets the window title ("KHost Cue"); on Catalyst, `PinToMobilePreviewViewport` locks the window to the 393×852 mobile-preview size on first layout, then releases it back to resizable. |

The QR scanner (`IQrScanner`) is conditionally compiled rather than platform-folder-only: `MauiQrScanner` (Android/iOS, backed by the `BarcodeScanning` package — ML Kit / Apple Vision) vs. `UnsupportedQrScanner` (Windows/Catalyst, a no-op) are both registered from `MauiProgram.cs` behind `#if ANDROID || IOS`, so the KaraFun sheet can resolve `IQrScanner` via DI on every head even where scanning isn't possible (the scan button itself is hidden there).

## See also

- [Data storage](Data-Storage) — the JSON store pattern, file layout, atomic writes, per-singer namespacing.
- [UI components](UI-Components) — the Razor component conventions, `Sheet.razor`, gesture JS modules.
- [External services](Clients-Library) — the `KHost.Mobile.Clients` lookups in detail (iTunes, Deezer, LRCLIB, GitHub, playlist import).
- [Building & testing](Building-and-Testing) — build commands per head, workload gotchas, test suites.
- [Conventions](Conventions) — code style, async/logging patterns, the store/client-backend/Blazor-component templates.
- [Roadmap](Roadmap) — the deferred KHost.Online integration and what changes when it lands.
