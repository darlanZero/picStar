# Search & Filtering

PicStar provides a floating search entry point across all main tabs (`Home`, `Popular`, `Favorites`, `Settings`), live autocomplete, navigable sort chips, and a dedicated search-results filter modal.

## Relevant Files

- [`OverlaysAndModals.kt`](../../app/src/main/java/com/picstar/app/ui/screens/OverlaysAndModals.kt) (`SearchOverlayModal`, `SearchFiltersModal`)
- [`HomeScreen.kt`](../../app/src/main/java/com/picstar/app/ui/screens/HomeScreen.kt) (Search results header, sort chips, and `Popular ⌄` dropdown)
- [`PicStarViewModel.kt`](../../app/src/main/java/com/picstar/app/data/PicStarViewModel.kt)
- [`PixEzApiClient.kt`](../../app/src/main/java/com/picstar/app/api/PixEzApiClient.kt) (`searchIllusts`, `fetchTrendingTags`, `fetchAutocompleteSuggestions`)
- [`Models.kt`](../../app/src/main/java/com/picstar/app/model/Models.kt) (`SearchFilters`, `SearchSortOption`, `SearchWorkType`, `SearchDateRange`, `SearchLikeFilter`)

---

## Search Overlay (`SearchOverlayModal`)

- **Default state (< 2 characters)**: Displays persisted **Recent searches** (`PicStarRepository`) and **Recommended tags** (`/v1/trending-tags/illust`).
- **Live dropdown (>= 2 characters)**: Debounced autocomplete (`/v2/search/autocomplete`) and quick results across illustrations, artists, and tags.

---

## Sort Chips & Filter Modal

When search results are active on `HomeScreen`:
- **Sort Chips**:
  - `Newest` (`date_desc`)
  - `Popular ⌄` — unified chip with a `DropdownMenu` to select `Popular (All)`, `Popular · Male`, or `Popular · Female` (`popular_desc`, `popular_male_desc`, `popular_female_desc`).
  - `Oldest` (`date_asc`)
- **Floating Filter Button (`SearchFiltersModal`)** (visible only in search results mode):
  - **Work Type**: All (`Illustrations + Manga + Ugoira`), `Illustrations + Ugoira`, `Illustrations only`, `Manga only`, `Ugoira only`, `Novels`.
  - **Posting Date**: Any time, Past 24 hours, Past week, Past month, Past 6 months, Past year (`start_date` / `end_date`).
  - **Minimum Likes**: Any, 100+, 500+, 1,000+, 5,000+, 10,000+.
  - **Toggles**: **Show AI-generated works** and **Show mature content (R-18)**.

---

## Tag Search Back-Navigation

- Tapping a `#tag` inside `IllustrationDetailModal` calls `openTagSearchFromDetail(tag.name)`, saving the active `detailStack` in `savedDetailStackBeforeSearch`.
- Pressing system Back while viewing those search results invokes `returnFromSearchOrRestoreDetail()` in `MainActivity`'s `BackHandler`, restoring the exact post and scroll position instead of exiting the app.
