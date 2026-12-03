# Creator Profiles & Artist Discovery

This module covers creator/user profiles, tab navigation, work-type filtering, state caching, and PicStar's signature **"Other artists to follow"** discovery flow.

## Relevant Files

- [`OverlaysAndModals.kt`](../../app/src/main/java/com/picstar/app/ui/screens/OverlaysAndModals.kt) (`ArtistProfileModal`, `artistUserListTab`)
- [`ArtworkComponents.kt`](../../app/src/main/java/com/picstar/app/ui/components/ArtworkComponents.kt) (`OtherArtistsToFollowDrawer`, `ArtistShowcaseCard`)
- [`PicStarViewModel.kt`](../../app/src/main/java/com/picstar/app/data/PicStarViewModel.kt) (`ArtistProfileCacheState`, `artistProfileCache`, `artistScrollPositions`)
- [`PixEzApiClient.kt`](../../app/src/main/java/com/picstar/app/api/PixEzApiClient.kt)
- [`Models.kt`](../../app/src/main/java/com/picstar/app/model/Models.kt) (`ArtistCard`, `ArtistProfileTab`, `ArtistWorkFilter`)

---

## Creator Profile (`ArtistProfileModal`)

### Header & Social Links
- Displays the creator's avatar on the right, name, handle, following/followers/MyPixiv counts, bio, and follow button.
- Renders clickable **Website** (`webpage`) and **Twitter/X** (`twitterUrl` / `twitterAccount`) pills via `LocalUriHandler`.

### Profile Tabs (`ArtistProfileTab`)
1. **Works**:
   - Filterable via `ArtistWorkFilter` chips: `All` (no `type` query param), `Illustrations` (`type=illust`), `Manga` (`type=manga`), and `Manga Series` (`type=manga` filtered by `seriesId`/`seriesTitle`).
   - Displays an explicit empty state (`"No illustrations posted in Works yet."`) for regular users (e.g. visited from comments or bookmark lists) who have no posted works.
2. **Likes**: Public bookmarked illustrations (`/v1/user/bookmarks/illust`).
3. **Following**: Creators followed by this user (`/v1/user/following`).
4. **MyPixiv**: MyPixiv connections (`/v1/user/mypixiv`).
5. **Followers**: Users following this creator (`/v1/user/follower`).

### Profile State & Scroll Caching
- `ArtistProfileModal` is keyed by `key(artist.id)` with a `LazyListState` synced to `viewModel.artistScrollPositions[artist.id]`.
- `PicStarViewModel` stores `ArtistProfileCacheState` per `artistId` (active tab, `Works` filter, and loaded lists for all 5 tabs).
- Navigating into a post or another creator's profile and pressing Back restores the exact tab, filter, loaded results, and scroll offset without re-fetching.

---

## "Other Artists to Follow" Discovery

- Whenever the user taps **Follow** on any artist (in the Home carousel, Post Detail, or Creator Profile), `PicStarViewModel` queries `/v1/user/related?seed_user_id=<id>`.
- `OtherArtistsToFollowDrawer` expands inline with related creators, their avatars, and their latest artworks.
