# Home, Popular & Spotlights

This module covers the primary discovery feeds across the **Home** (`For You`, `Following`) and **Popular** tabs, as well as **Pixivision Spotlights**.

## Relevant Files

- [`HomeScreen.kt`](../../app/src/main/java/com/picstar/app/ui/screens/HomeScreen.kt)
- [`PopularScreen.kt`](../../app/src/main/java/com/picstar/app/ui/screens/PopularScreen.kt)
- [`ArtworkComponents.kt`](../../app/src/main/java/com/picstar/app/ui/components/ArtworkComponents.kt)
- [`OverlaysAndModals.kt`](../../app/src/main/java/com/picstar/app/ui/screens/OverlaysAndModals.kt) (`SpotlightDetailModal`, `AllArtistsModal`)
- [`PixEzApiClient.kt`](../../app/src/main/java/com/picstar/app/api/PixEzApiClient.kt)

---

## Home Tab Structure

### 1. `For You`
- **Pixivision Spotlights (`HighlightsCarouselSection`)**:
  - Fetches editorial spotlights from `/v1/spotlight/articles?filter=for_android&category=all`.
  - Auto-advances when `autoplayCarousel` is enabled.
  - Tapping a card opens `SpotlightDetailModal`, which loads `articleUrl` inside a WebView and intercepts `pixiv.net/.../artworks/<id>` and `pixiv.net/.../users/<id>` links so they open natively in PicStar via `openIllustById` / `openArtistById`.
- **Recommended Artists Carousel (`ArtistShowcaseCard`)**:
  - Shows up to **10** artists in the horizontal pager, with a **View more** button opening `AllArtistsModal`.
  - Each card places the artist's **profile picture on the right** and displays their **5 latest illustrations** inside the card.
- **Recommended Illustrations**:
  - 2-column infinite-scrolling grid powered by `/v1/illust/recommended`.

### 2. `Following`
- Toggleable sort mode (`FollowingSortMode`):
  - **Latest works** (`/v2/illust/follow?restrict=all`): chronological feed of illustrations from followed creators.
  - **By followed artists** (`/v1/user/following`): artist showcase cards listing followed creators with their recent works.

---

## Popular Rankings (`PopularScreen`)

Powered by `/v1/illust/ranking`, selectable via horizontal filter chips (`RankingMode`):

| Mode | API `mode` parameter |
| :--- | :--- |
| Daily | `day` |
| For Male | `day_male` |
| For Female | `day_female` |
| Original | `week_original` |
| Rookie | `week_rookie` |
| Weekly | `week` |
| Monthly | `month` |
| AI | `day_ai` |
| R-18 | `day_r18` |
| R-18 AI | `day_r18_ai` |
| R-18 Weekly | `week_r18` |
| R-18G | `week_r18g` |
