# Posts, Media, Comments & Bookmarks

This module handles illustration/manga/ugoira post details, fullscreen media viewing, comment interactions (including Pixiv stickers and inline emojis), and bookmarks/favorites.

## Relevant Files

- [`OverlaysAndModals.kt`](../../app/src/main/java/com/picstar/app/ui/screens/OverlaysAndModals.kt) (`IllustrationDetailModal`, `FullscreenImageViewerModal`, `BookmarkUsersModal`)
- [`FavoritesScreen.kt`](../../app/src/main/java/com/picstar/app/ui/screens/FavoritesScreen.kt)
- [`ArtworkComponents.kt`](../../app/src/main/java/com/picstar/app/ui/components/ArtworkComponents.kt) (`PximgNetworkImage`, `UgoiraAnimationPlayer`)
- [`PicStarViewModel.kt`](../../app/src/main/java/com/picstar/app/data/PicStarViewModel.kt)
- [`PixEzApiClient.kt`](../../app/src/main/java/com/picstar/app/api/PixEzApiClient.kt)
- [`Models.kt`](../../app/src/main/java/com/picstar/app/model/Models.kt) (`IllustItem`, `IllustComment`, `PixivCommentCatalog`)

---

## Post Detail (`IllustrationDetailModal`)

### Scroll Preservation & Detail Caching
- Wrapped in `key(illust.id)` with a `LazyListState` restored from `viewModel.detailScrollPositions[illust.id]`.
- Opening a recommended post from `More Like This` always starts at `(0, 0)`.
- Navigating back (`popDetail`) restores the exact scroll position of the previous post and reads `relatedIllustsCache`, `commentsCache`, and `ugoiraCache` from `PicStarViewModel` without re-fetching.

### Animated Bookmark Transition
- **Multi-image posts**: while scrolling through images above the title, a **floating Bookmark pill** stays anchored at the bottom-right.
- **At the title (or single-image/Ugoira posts)**: the floating pill transitions smoothly (`AnimatedVisibility`) into `PulsingHeartBookmarkButton` next to the title — a **pulsing outline heart** when unbookmarked and a **pulsing filled heart** when bookmarked.

### Fullscreen Viewer & Long-Press Download
- **Single tap** on any page (or the `⛶ Fullscreen` button on Ugoira) opens `FullscreenImageViewerModal` with `HorizontalPager`, pinch-to-zoom (`detectTransformGestures`), and double-tap zoom.
- **Long press** triggers `downloadIllustrationOnLongPress`, saving the artwork (or Ugoira `.zip`) to the user's SAF folder **only if** `downloadFolderUri` is configured in Settings.

### Linked Captions & Translated Tags
- `buildLinkedDescription` highlights both `https://...` URLs and bare domains (e.g., `subscribestar.adult/...`) using `LinkAnnotation.Url` so tapping opens the browser.
- Each tag chip displays `#tag.name` alongside `tag.translatedName` when available. Tapping a tag calls `openTagSearchFromDetail(tag.name)`, saving `detailStack` so pressing Back from search results returns to the originating post.

### Ugoira Playback
- Fetches `/v1/ugoira/metadata`, downloads the frame `.zip` with `Referer: https://app-api.pixiv.net/`, decodes frames in memory (`ZipInputStream`), and plays them in `UgoiraAnimationPlayer` respecting each frame's `delayMs`.

---

## Comments, Stickers & Emojis

- **Collapsible Dropdown**: Comments start collapsed so users can scroll straight to `More Like This` recommendations.
- **Rich Rendering**:
  - **Stickers (`stamp`)**: Parses `stamp.stamp_id` and `stamp.stamp_url` from `/v3/illust/comments` and renders the sticker image inside the comment card.
  - **Inline Emojis**: `PixivCommentText` matches tokens like `(heart)`, `(normal)`, `(shame2)` against `PixivCommentCatalog.emojiByTag` and renders them inline via `InlineTextContent`.
- **Composer (`CommentComposerCard`)**:
  - 140-character input, `Reply` target support (`parent_comment_id`), and an **Emoji / Stickers** picker (`POST /v1/illust/comment/add`).

---

## Bookmarks & Favorites

- Tapping `♡ <count> bookmarks ›` on a post opens `BookmarkUsersModal` (`/v1/illust/bookmark/users`); tapping any user opens their profile.
- `FavoritesScreen` displays the authenticated user's bookmarked works (`/v1/user/bookmarks/illust`) with dynamic tag filter chips.
