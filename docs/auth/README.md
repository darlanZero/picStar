# Authentication & Session Gate

PicStar enforces a strict authentication gate: the main app (`Home`, `Popular`, `Favorites`, `Settings`) cannot be accessed until a valid Pixiv OAuth2 session is connected.

## Relevant Files

- [`LoginScreen.kt`](../../app/src/main/java/com/picstar/app/ui/screens/LoginScreen.kt)
- [`OverlaysAndModals.kt`](../../app/src/main/java/com/picstar/app/ui/screens/OverlaysAndModals.kt) (`PixivOAuthWebViewModal`)
- [`PixEzApiClient.kt`](../../app/src/main/java/com/picstar/app/api/PixEzApiClient.kt) (`createPkceLoginSession`, `exchangeAuthorizationCode`, `refreshAuthToken`)
- [`PicStarViewModel.kt`](../../app/src/main/java/com/picstar/app/data/PicStarViewModel.kt)
- [`PicStarRepository.kt`](../../app/src/main/java/com/picstar/app/data/PicStarRepository.kt)
- [`MainActivity.kt`](../../app/src/main/java/com/picstar/app/MainActivity.kt)

---

## OAuth2 PKCE Flow

```mermaid
sequenceDiagram
    participant User
    participant Login as LoginScreen / WebView
    participant Pixiv as app-api.pixiv.net
    participant VM as PicStarViewModel
    participant Repo as PicStarRepository

    User->>Login: Tap "Sign in with Pixiv"
    Login->>VM: startPixivOAuthWebView()
    VM->>Pixiv: Generate PKCE (code_verifier, S256 code_challenge)
    Login->>Pixiv: Load /web/v1/login in WebView
    Pixiv-->>Login: Redirect pixiv://account/login?code=...
    Login->>VM: handlePixivOAuthCallbackCode(code)
    VM->>Pixiv: POST /auth/token (grant_type=authorization_code)
    Pixiv-->>VM: access_token, refresh_token, user profile
    VM->>Repo: saveUserSettings(...)
    VM->>VM: loadAllAuthenticatedFeeds()
```

### Session Lifecycle
1. **Cold Start (`initializeSession`)**: `PicStarViewModel` loads saved tokens from `PicStarRepository`. If a `pixivRefreshToken` exists, `refreshSessionAndLoadFeeds` silently refreshes the `access_token` before loading feeds.
2. **Auth Gate (`PicStarAppShell`)**: If `!viewModel.userSettings.isPixivConnected`, `MainActivity` renders only `LoginScreen` and `PixivOAuthWebViewModal`.
3. **Client Headers**: Every authenticated request to `app-api.pixiv.net` includes `Authorization: Bearer <token>`, `X-Client-Time`, and `X-Client-Hash` (MD5 of timestamp + Pixiv client hash salt) via `PixEzApiClient.generateClientHeaders()`.
