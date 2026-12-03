# PicStar Architecture Documentation

This directory documents the technical architecture of **PicStar**, a native Android Pixiv client written in **Kotlin** and **Jetpack Compose** (`compileSdk = 35`, `minSdk = 26`).

---

## High-Level Architecture

PicStar follows a reactive, single-ViewModel unidirectional data flow:

```mermaid
flowchart TD
    UI["Jetpack Compose UI\n(MainActivity, Screens, Modals, Components)"]
    VM["PicStarViewModel\n(UI State, Navigation Stack, In-Memory Caches)"]
    API["PixEzApiClient\n(Pixiv OAuth2 PKCE + App-API HTTP Client)"]
    REPO["PicStarRepository\n(SharedPreferences Session & Settings)"]
    SAF["Android SAF / DocumentsContract\n(Long-Press Media Downloads)"]

    UI -->|"User actions / intents"| VM
    VM -->|"Compose Snapshot State"| UI
    VM <-->|"REST / Media bytes"| API
    VM <-->|"Persist tokens & prefs"| REPO
    VM -->|"Save artwork / Ugoira ZIP"| SAF
```

### Core Layers

| Layer | Package / File | Responsibility |
| :--- | :--- | :--- |
| **Entry & Shell** | [`MainActivity.kt`](../app/src/main/java/com/picstar/app/MainActivity.kt) | Hosts `PicStarAppShell`, authentication gate, `Scaffold` (top bar + bottom nav), `BackHandler` priority chain, and fullscreen overlay layering. |
| **State & Caches** | [`PicStarViewModel.kt`](../app/src/main/java/com/picstar/app/data/PicStarViewModel.kt) | Holds Compose state (`mutableStateOf`, `mutableStateListOf`, `mutableStateMapOf`), `detailStack`, feed pagination, search filters, download logic, and in-memory detail/profile caches. |
| **Persistence** | [`PicStarRepository.kt`](../app/src/main/java/com/picstar/app/data/PicStarRepository.kt) | Persists OAuth tokens, user profile metadata, theme, download folder URI, and recent search history in `SharedPreferences`. |
| **Networking** | [`PixEzApiClient.kt`](../app/src/main/java/com/picstar/app/api/PixEzApiClient.kt) | Implements Pixiv OAuth2 PKCE, App-API JSON endpoints (`app-api.pixiv.net`), Pixiv client headers (`X-Client-Time`, `X-Client-Hash`), bitmap loading (`Referer` header), and Ugoira ZIP frame decoding. |
| **Domain Models** | [`Models.kt`](../app/src/main/java/com/picstar/app/model/Models.kt) | Defines `IllustItem`, `ArtistCard`, `HighlightCard`, `IllustComment`, `DetailRoute`, `SearchFilters`, `UserSettings`, and `PixivCommentCatalog`. |
| **UI Screens & Modals** | `app/src/main/java/com/picstar/app/ui/` | Composable screens (`HomeScreen`, `PopularScreen`, `FavoritesScreen`, `SettingsScreen`, `LoginScreen`), reusable cards (`ArtworkComponents.kt`), theme tokens (`Theme.kt`), and fullscreen modals (`OverlaysAndModals.kt`). |

---

## Navigation & Overlay Layering

`MainActivity.kt` renders main tabs inside a `Scaffold` and places fullscreen overlays **above** the `Scaffold` so the top bar and bottom navigation bar are hidden whenever inspecting a post, creator profile, spotlight article, or search modal:

1. `AllArtistsModal` (Full list of recommended artists)
2. `SpotlightDetailModal` (Pixivision editorial WebView; stays underneath `detailStack` so opening an artwork or artist from a Spotlight returns to the Spotlight on back)
3. `detailStack` (`DetailRoute.Illust` -> `IllustrationDetailModal`, `DetailRoute.Artist` -> `ArtistProfileModal`)
4. `BookmarkUsersModal` (Users who bookmarked an illustration)
5. `FullscreenImageViewerModal` (Pinch-zoomable image & Ugoira viewer)
6. `SearchOverlayModal` & `SearchFiltersModal`

---

## Module Documentation Index

- [**Authentication & Session Gate (`docs/auth`)**](auth/README.md) — OAuth2 PKCE flow, WebView redirect interception, token refresh, and login gate.
- [**Home, Popular & Spotlights (`docs/feeds`)**](feeds/README.md) — `For You` & `Following` feeds, Pixivision Spotlights, and Popular rankings.
- [**Posts, Media, Comments & Bookmarks (`docs/posts`)**](posts/README.md) — Post detail UX, animated bookmark button, fullscreen viewer, Ugoira playback, stickers/emojis in comments, and Favorites.
- [**Creator Profiles & Discovery (`docs/profiles`)**](profiles/README.md) — Profile tabs, `Works` type filters, in-memory profile/scroll caching, and "Other artists to follow".
- [**Search & Filtering (`docs/search`)**](search/README.md) — Floating search, autocomplete, sort chips (`Popular ⌄` dropdown), filter modal, and tag-search back restoration.
- [**Settings, Themes & Downloads (`docs/settings`)**](settings/README.md) — Preferences, theming, `pximg` proxy selection, and SAF long-press downloads.
