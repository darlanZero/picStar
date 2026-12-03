# Settings, Themes & Downloads

This module manages user preferences, visual themes, Pixiv image proxy configuration, and Storage Access Framework (SAF) media downloads.

## Relevant Files

- [`SettingsScreen.kt`](../../app/src/main/java/com/picstar/app/ui/screens/SettingsScreen.kt)
- [`Theme.kt`](../../app/src/main/java/com/picstar/app/ui/theme/Theme.kt)
- [`PicStarViewModel.kt`](../../app/src/main/java/com/picstar/app/data/PicStarViewModel.kt)
- [`PicStarRepository.kt`](../../app/src/main/java/com/picstar/app/data/PicStarRepository.kt)
- [`Models.kt`](../../app/src/main/java/com/picstar/app/model/Models.kt) (`UserSettings`, `ThemeMode`)

---

## Settings Sections

1. **Profile**: Edit local display metadata and sign out (`clearAuthSession`).
2. **Preferences**: Carousel autoplay and preview resolution toggles.
3. **Download Settings**:
   - **Download folder (Images & Ugoira)**: Uses `ActivityResultContracts.OpenDocumentTree()` with `takePersistableUriPermission` to store a persistent SAF tree URI (`downloadFolderUri`). Long-press downloading on posts is gated on this setting.
   - **Image quality**: `Original quality`, `Large`, or `Medium`.
   - **File naming**: `Artist — Title`, `Title — ID`, or `Pixiv_ID_Page`.
   - **Pximg Image Host**: `i.pximg.net (Direct + Referer)` or `i.pixiv.re (Mirror)`.
4. **Theme**: Switches `ThemeMode` tokens dynamically across the app via `LocalPicStarColors`.
5. **About**: App version and architecture summary.

---

## Media Download Pipeline (`downloadIllustrationOnLongPress`)

1. Checks `userSettings.downloadFolderUri`; if blank, aborts and prompts the user via Toast to configure a folder first.
2. Resolves the target URL (Ugoira `.zip` from `/v1/ugoira/metadata` or image URL matching `imageQuality` and `imageHostProxy`).
3. Downloads raw bytes via `PixEzApiClient.downloadPximgBytes` with `Referer: https://app-api.pixiv.net/`.
4. Writes the file into the user-selected SAF tree using `DocumentsContract.createDocument` and `contentResolver.openOutputStream`.
